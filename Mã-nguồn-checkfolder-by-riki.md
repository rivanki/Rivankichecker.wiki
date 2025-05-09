import os
import re
import tkinter as tk
from tkinter import filedialog, scrolledtext, messagebox, ttk
import threading
import platform
import subprocess
import concurrent.futures

# Biến cờ để dừng luồng
stop_requested = False

# --- Cấu hình giao diện Hacker ---
HACKER_FONT = ('Consolas', 10, 'normal')
HACKER_FONT_BOLD = ('Consolas', 10, 'bold')
BG_COLOR = "#1e1e1e"
FG_COLOR = "#33FF33"
FG_COLOR_ACCENT = "#50FA7B"
DISABLED_FG_COLOR = "#777777"
BUTTON_BG = "#333333"
BUTTON_ACTIVE_BG = "#555555"
ENTRY_BG = "#2a2a2a"
PROGRESS_TROUGH_COLOR = "#444444"
PROGRESS_BAR_COLOR = FG_COLOR_ACCENT
OUTPUT_DIR_NAME = "filtered_cookies"
# Danh sách các loại cookie cụ thể được hỗ trợ (dùng cho "ALL DOMAINS")
ALL_SPECIFIC_COOKIE_TYPES = ["yahoo", "gmail", "outlook", "hotmail", "facebook", "instagram"]


def chon_thu_muc():
    thu_muc_da_chon = filedialog.askdirectory()
    if thu_muc_da_chon:
        entry_thu_muc_input.delete(0, tk.END)
        entry_thu_muc_input.insert(0, thu_muc_da_chon)

def open_output_folder():
    output_path = os.path.abspath(OUTPUT_DIR_NAME)
    if not os.path.exists(output_path):
        messagebox.showwarning("Thông báo", f"Thư mục output '{OUTPUT_DIR_NAME}' chưa được tạo. Hãy chạy lọc trước.")
        return
    try:
        system = platform.system()
        if system == "Windows":
            os.startfile(output_path)
        elif system == "Darwin": # macOS
            subprocess.run(["open", output_path], check=False)
        else: # Linux
            subprocess.run(["xdg-open", output_path], check=False)
        print_output_threadsafe(f"[INFO] Đã mở thư mục output: {output_path}\n")
    except Exception as e:
        messagebox.showerror("Lỗi", f"Không thể mở thư mục output: {e}")
        print_output_threadsafe(f"[LỖI] Không thể mở thư mục output '{output_path}': {e}\n")


def tim_file_txt(thu_muc_goc):
    cac_file_txt = []
    if thu_muc_goc:
        try:
            for thu_muc_hien_tai, _, cac_file in os.walk(thu_muc_goc):
                if stop_requested: return [] 
                for ten_file in cac_file:
                    if ten_file.lower().endswith(".txt"):
                        cac_file_txt.append(os.path.join(thu_muc_hien_tai, ten_file))
        except Exception as e: return [] 
    return cac_file_txt


def tim_cookie_trong_file(file_path_arg, mau_cookie_arg):
    global stop_requested 
    cac_dong_cookie_trong_file = []
    try:
        with open(file_path_arg, 'r', encoding='utf-8', errors='ignore') as f:
            for dong in f:
                if stop_requested: return None 
                stripped_dong = dong.strip()
                if mau_cookie_arg.match(stripped_dong):
                    cac_dong_cookie_trong_file.append((file_path_arg, stripped_dong))
    except Exception: return [] # Trả về list rỗng nếu có lỗi file, None nếu do stop_requested
    return cac_dong_cookie_trong_file


def loc_va_luu_cookie_theo_ban_cu(danh_sach_all_cookies_input, cac_loai_loc_da_chon, progress_bar_filter_write, total_source_files_to_filter, thu_muc_ket_qua_base=OUTPUT_DIR_NAME):
    global stop_requested
    
    try:
        os.makedirs(thu_muc_ket_qua_base, exist_ok=True)
    except Exception as e:
        print_output_threadsafe(f"[LỖI] Không thể tạo thư mục chính '{thu_muc_ket_qua_base}': {e}\n")
        return {}, set()

    # Bước 1: Nhóm tất cả cookie theo file nguồn gốc của chúng
    cookies_grouped_by_source_file = {}
    for original_file_path, cookie_line in danh_sach_all_cookies_input:
        if original_file_path not in cookies_grouped_by_source_file:
            cookies_grouped_by_source_file[original_file_path] = []
        cookies_grouped_by_source_file[original_file_path].append(cookie_line)
    
    print_output_threadsafe(f"[INFO] Đã nhóm cookie từ {len(cookies_grouped_by_source_file)} file nguồn. Bắt đầu lọc và ghi...\n")

    thong_ke_loc_final = {} 
    source_files_that_contributed_to_output = set() 
    
    processed_source_files_count = 0
    # total_source_files_to_process đã được truyền vào là total_source_files_to_filter

    # Bước 2: Duyệt qua từng file nguồn đã được nhóm
    for original_file_path, list_of_cookies_in_this_file in cookies_grouped_by_source_file.items():
        if stop_requested:
            print_output_threadsafe("[INFO] Quá trình lọc và ghi bị dừng (khi duyệt file nguồn).\n")
            break
        
        original_file_basename = os.path.basename(original_file_path)
        source_folder_path_for_header = os.path.dirname(original_file_path) 
        # Chọn kiểu header bạn muốn:
        header_line_to_write = f"# Đường dẫn thư mục gốc: {source_folder_path_for_header}\n"
        # header_line_to_write = f"# SourceFile: {original_file_path}\n" # Bỏ comment dòng này nếu muốn cả đường dẫn file

        # Với mỗi file nguồn, duyệt qua các loại lọc người dùng chọn (đã được expand nếu là "all")
        for loai_loc_item in cac_loai_loc_da_chon:
            if stop_requested: break

            domain_to_check_in_cookie = ""
            if loai_loc_item == "yahoo": domain_to_check_in_cookie = ".yahoo.com"
            elif loai_loc_item == "gmail": domain_to_check_in_cookie = ".google.com"
            elif loai_loc_item == "outlook": domain_to_check_in_cookie = ".outlook.com" # Có thể gộp .live.com ở đây
            elif loai_loc_item == "hotmail": domain_to_check_in_cookie = ".live.com"   # Hoặc để riêng
            elif loai_loc_item == "facebook": domain_to_check_in_cookie = ".facebook.com"
            elif loai_loc_item == "instagram": domain_to_check_in_cookie = ".instagram.com"
            else: # Bỏ qua nếu có loại lọc không xác định
                continue 

            # Tạo thư mục và file đích cho loại này
            thu_muc_cho_loai_nay = os.path.join(thu_muc_ket_qua_base, loai_loc_item)
            try:
                os.makedirs(thu_muc_cho_loai_nay, exist_ok=True)
            except Exception as e_mkdir_type:
                print_output_threadsafe(f"[LỖI] Tạo thư_muc_loai '{thu_muc_cho_loai_nay}' thất bại: {e_mkdir_type}\n")
                continue 

            destination_file_path = os.path.join(thu_muc_cho_loai_nay, original_file_basename)
            
            cookies_to_write_for_this_dest_file = []
            for cookie_line in list_of_cookies_in_this_file: # Lọc từ danh sách cookie của file nguồn hiện tại
                if stop_requested: break
                try:
                    cookie_domain = cookie_line.split('\t')[0]
                    # Kiểm tra domain
                    # Điều chỉnh `.live.com` nếu gộp với outlook
                    if (domain_to_check_in_cookie in cookie_domain) or \
                       (loai_loc_item == "outlook" and ".live.com" in cookie_domain): # Xử lý đặc biệt cho outlook/live
                        cookies_to_write_for_this_dest_file.append(cookie_line)
                        
                        if loai_loc_item not in thong_ke_loc_final:
                            thong_ke_loc_final[loai_loc_item] = 0
                        thong_ke_loc_final[loai_loc_item] += 1
                        source_files_that_contributed_to_output.add(original_file_path)
                except IndexError:
                    continue 
                if stop_requested: break # Kiểm tra dừng sau mỗi cookie line

            if cookies_to_write_for_this_dest_file: # Chỉ ghi file nếu có cookie phù hợp
                try:
                    with open(destination_file_path, 'w', encoding='utf-8') as f_out: # Mở 'w' cho mỗi cặp (loai_loc, original_basename)
                        f_out.write(header_line_to_write) 
                        for ck_line in cookies_to_write_for_this_dest_file:
                            f_out.write(f"{ck_line}\n")
                    # print_output_threadsafe(f"[INFO] Đã ghi {len(cookies_to_write_for_this_dest_file)} cookie vào {destination_file_path}\n")
                except Exception as e_write_final:
                    print_output_threadsafe(f"[LỖI] Ghi file đích '{destination_file_path}' thất bại: {e_write_final}\n")
            # Nếu không có cookie nào được ghi, file đích sẽ không được tạo hoặc là file rỗng (do mở 'w').
            # Bạn có thể thêm logic xóa file rỗng ở đây nếu muốn.
            
            if stop_requested: break 
        
        processed_source_files_count += 1
        update_progress_threadsafe(progress_bar_filter_write, (processed_source_files_count / total_source_files_to_filter) * 100 if total_source_files_to_filter > 0 else 0)
        if stop_requested: break

    if stop_requested:
         print_output_threadsafe("[INFO] Quá trình lọc và ghi bị dừng (hoàn tất vòng lặp file nguồn).\n")

    return thong_ke_loc_final, source_files_that_contributed_to_output


def thuc_hien_loc():
    global stop_requested
    
    thu_muc_goc = entry_thu_muc_input.get()
    if not thu_muc_goc:
        messagebox.showerror("Lỗi Input", "Vui lòng chọn thư mục đầu vào.")
        reset_ui_state()
        return

    # Xử lý lựa chọn loại cookie, expand "all"
    selected_specific_types = [
        loai_key for loai_key, var in checkbox_vars.items() 
        if var.get() and loai_key != "all"
    ]
    
    cac_loai_loc_chon_final = []
    if checkbox_vars["all"].get():
        cac_loai_loc_chon_final = ALL_SPECIFIC_COOKIE_TYPES[:] # Copy list
    else:
        cac_loai_loc_chon_final = selected_specific_types

    if not cac_loai_loc_chon_final: # Nếu không có gì được chọn
        messagebox.showerror("Lỗi Input", "Vui lòng chọn ít nhất một loại cookie để lọc.")
        reset_ui_state()
        return

    xoa_file_goc_val = xoa_file_goc_var.get()
    mau_cookie = re.compile(r"^[^\s]+\t(?:TRUE|FALSE)\t[^\s]+\t(?:TRUE|FALSE)\t\d+\t[^\s]+\t.+", re.IGNORECASE)

    default_thread_val = 4
    try:
        cpu_cores = os.cpu_count()
        if cpu_cores: default_thread_val = min(max(cpu_cores, 2), 16) 
    except NotImplementedError: pass

    try:
        num_threads_str = entry_so_luong.get().strip()
        if not num_threads_str: num_threads = default_thread_val
        else:
            num_threads = int(num_threads_str)
            if not 1 <= num_threads <= 50: num_threads = min(max(num_threads, 1), 50)
        if num_threads_str and int(num_threads_str) != num_threads : # Nếu có điều chỉnh
             print_output_threadsafe(f"[CẢNH BÁO] Số luồng được điều chỉnh thành {num_threads} (giới hạn 1-50).\n")
        elif not num_threads_str:
             print_output_threadsafe(f"[INFO] Sử dụng {num_threads} luồng mặc định.\n")

    except ValueError:
        num_threads = default_thread_val
        print_output_threadsafe(f"[LỖI] Số luồng không hợp lệ. Sử dụng {num_threads} luồng mặc định.\n")

    print_output_threadsafe(">>> Bắt đầu tìm kiếm file .txt...\n")
    update_progress_threadsafe(progress_bar_files, 0)
    update_progress_threadsafe(progress_bar_filter_write, 0) # Thanh progress thứ 2
    
    cac_file_txt = tim_file_txt(thu_muc_goc) 
    if stop_requested: #... (xử lý dừng)
        print_output_threadsafe(">>> Quá trình bị hủy bỏ trong khi tìm danh sách file.\n")
        reset_ui_state()
        return
    if not cac_file_txt: #... (xử lý không có file)
        print_output_threadsafe(">>> Không tìm thấy file .txt nào trong thư mục đã chọn.\n")
        messagebox.showinfo("Thông báo", "Không tìm thấy file .txt nào.")
        reset_ui_state()
        return

    print_output_threadsafe(f">>> Tìm thấy {len(cac_file_txt)} file .txt. Bắt đầu quét cookie với {num_threads} luồng...\n")
    
    all_cookies_collected = [] 
    total_files_to_scan = len(cac_file_txt) # Đổi tên biến cho rõ ràng
    files_scanned_count = 0 # Đổi tên biến

    with concurrent.futures.ThreadPoolExecutor(max_workers=num_threads) as executor:
        future_to_filepath = {executor.submit(tim_cookie_trong_file, fp, mau_cookie): fp for fp in cac_file_txt}
        for future in concurrent.futures.as_completed(future_to_filepath):
            if stop_requested: #... (xử lý dừng)
                for f_to_cancel, _ in future_to_filepath.items():
                    if not f_to_cancel.done(): f_to_cancel.cancel()
                break 
            filepath_processed = future_to_filepath[future]
            basename_processed = os.path.basename(filepath_processed)
            try:
                cookies_from_one_file = future.result() 
                if cookies_from_one_file is None and stop_requested: pass
                elif cookies_from_one_file: all_cookies_collected.extend(cookies_from_one_file)
            except concurrent.futures.CancelledError: print_output_threadsafe(f"[INFO] Tác vụ cho file {basename_processed} đã bị hủy.\n")
            except Exception as exc: print_output_threadsafe(f"[LỖI_THREAD] File {basename_processed} gây lỗi: {exc}\n")
            
            files_scanned_count += 1
            update_progress_threadsafe(progress_bar_files, (files_scanned_count / total_files_to_scan) * 100 if total_files_to_scan > 0 else 0)
            if stop_requested: break
    
    if stop_requested: #... (xử lý dừng)
        executor.shutdown(wait=False) 
        print_output_threadsafe(">>> Quá trình tìm cookie bị hủy bỏ (sau khi xử lý song song).\n")
        reset_ui_state()
        return

    total_cookies_found = len(all_cookies_collected)
    total_source_files_with_cookies = len(set(fp for fp, _ in all_cookies_collected)) # Số file nguồnユニーク có cookie

    print_output_threadsafe(f"\n>>> Quét xong. Tìm thấy {total_cookies_found} cookie từ {total_source_files_with_cookies} file nguồn. Bắt đầu lọc và ghi...\n")
    
    if total_cookies_found == 0: #... (xử lý khi không có cookie)
        print_output_threadsafe(">>> Không có cookie nào khớp regex ban đầu. Không có gì để lọc theo domain.\n")
        messagebox.showinfo("Thông báo", "Không tìm thấy cookie nào có định dạng hợp lệ trong các file đã quét.")
        reset_ui_state()
        return

    # Gọi hàm loc_va_luu_cookie mới
    results = loc_va_luu_cookie_theo_ban_cu(
        all_cookies_collected, 
        cac_loai_loc_chon_final, # Danh sách các loại cụ thể
        progress_bar_filter_write, # Truyền thanh progress thứ 2
        total_source_files_with_cookies # Tổng số file nguồn để tính progress
    )
    thong_ke_loc = results[0]
    files_that_yielded_filtered_cookies = results[1]

    if not stop_requested: #... (hiển thị thống kê)
        print_output_threadsafe("\n--- THỐNG KÊ LỌC COOKIE ---\n")
        if thong_ke_loc:
            for loai, so_luong in thong_ke_loc.items():
                print_output_threadsafe(f"  - {loai.capitalize()}: {so_luong} cookie (dòng)\n")
        else:
            print_output_threadsafe("  Không có cookie nào được lọc theo tiêu chí domain đã chọn.\n")
        
        print_output_threadsafe(f"\n>>> HOÀN TẤT! Cookie đã được xử lý và lưu trong thư mục '{OUTPUT_DIR_NAME}'.\n")
        if not thong_ke_loc and total_cookies_found > 0 :
             messagebox.showwarning("Hoàn tất", "Quá trình lọc hoàn tất, nhưng không có cookie nào khớp với lựa chọn domain của bạn.")
        elif thong_ke_loc : 
             messagebox.showinfo("Hoàn tất", "Đã hoàn tất quá trình lọc cookie!")


    if xoa_file_goc_val and not stop_requested: #... (xử lý xóa file gốc)
        if not files_that_yielded_filtered_cookies:
            print_output_threadsafe("\n>>> Không có file gốc nào bị xóa (do không có cookie nào được lọc).\n")
        else:
            print_output_threadsafe(f"\n>>> Bắt đầu xóa {len(files_that_yielded_filtered_cookies)} file gốc đã đóng góp cookie đã lọc...\n")
            deleted_count = 0
            for file_to_del in files_that_yielded_filtered_cookies:
                if stop_requested: #... (xử lý dừng)
                    print_output_threadsafe("[INFO] Quá trình xóa file bị dừng.\n")
                    break
                try:
                    os.remove(file_to_del)
                    print_output_threadsafe(f"    Đã xóa: {os.path.basename(file_to_del)}\n")
                    deleted_count += 1
                except Exception as e:
                    print_output_threadsafe(f"[LỖI] Không thể xóa {os.path.basename(file_to_del)}: {e}\n")
            if deleted_count > 0:
                 print_output_threadsafe(f">>> Đã xóa thành công {deleted_count} file gốc.\n")
    elif xoa_file_goc_val and stop_requested:
        print_output_threadsafe("\n>>> Quá trình xóa file gốc bị bỏ qua do đã dừng sớm.\n")

    reset_ui_state()

# --- Các hàm UI, thread-safe và mainloop (giữ nguyên) ---
def bat_dau_loc_thread(): #... (Giữ nguyên)
    global stop_requested
    stop_requested = False 

    btn_bat_dau.config(state=tk.DISABLED)
    btn_stop.config(state=tk.NORMAL)
    btn_xem_output.config(state=tk.DISABLED)
    entry_so_luong.config(state=tk.DISABLED) 
    text_output.config(state=tk.NORMAL)
    text_output.delete(1.0, tk.END)
    text_output.config(state=tk.DISABLED) 

    thread = threading.Thread(target=thuc_hien_loc, daemon=True)
    thread.start()

def yeu_cau_dung(): #... (Giữ nguyên)
    global stop_requested
    stop_requested = True
    print_output_threadsafe("[REQUEST] >>> Yêu cầu dừng được gửi <<<\n")
    btn_stop.config(state=tk.DISABLED)

def reset_ui_state(): #... (Giữ nguyên)
    btn_bat_dau.config(state=tk.NORMAL)
    btn_stop.config(state=tk.DISABLED)
    btn_xem_output.config(state=tk.NORMAL)
    entry_so_luong.config(state=tk.NORMAL) 

def print_output_threadsafe(text): #... (Giữ nguyên)
    if window.winfo_exists():
        window.update_idletasks() 
        window.after(0, lambda: print_output(text))

def update_progress_threadsafe(bar, value): #... (Giữ nguyên)
    if window.winfo_exists():
        window.update_idletasks()
        window.after(0, lambda: bar.config(value=value))

def print_output(text): #... (Giữ nguyên)
    if not text_output.winfo_exists(): return
    current_state = text_output.cget("state")
    text_output.config(state=tk.NORMAL)
    text_output.insert(tk.END, text)
    text_output.see(tk.END)
    if current_state == tk.DISABLED :
        text_output.config(state=tk.DISABLED)

window = tk.Tk()
window.title("CheckCKfolderByRivanki v3.6") 
window.configure(bg=BG_COLOR)
window.geometry("700x780") 

style = ttk.Style(window)
style.theme_use('clam') 
# ... (Toàn bộ style definitions giữ nguyên) ...
style.configure('.', font=HACKER_FONT, background=BG_COLOR, foreground=FG_COLOR)
style.configure('TLabel', font=HACKER_FONT, background=BG_COLOR, foreground=FG_COLOR)
style.configure('TButton', font=HACKER_FONT_BOLD, background=BUTTON_BG, foreground=FG_COLOR_ACCENT, padding=5, borderwidth=1)
style.map('TButton',
          background=[('active', BUTTON_ACTIVE_BG), ('disabled', BG_COLOR)],
          foreground=[('disabled', DISABLED_FG_COLOR)])
style.configure('TEntry', font=HACKER_FONT, fieldbackground=ENTRY_BG, foreground=FG_COLOR_ACCENT, insertcolor=FG_COLOR_ACCENT)
style.configure('TCheckbutton', font=HACKER_FONT, background=BG_COLOR, foreground=FG_COLOR) 
style.map('TCheckbutton',
    indicatorcolor=[('selected', FG_COLOR_ACCENT), ('!selected', BUTTON_BG), ('disabled', BG_COLOR)], 
    foreground=[('disabled', DISABLED_FG_COLOR)])

style.configure('TLabelframe', font=HACKER_FONT, background=BG_COLOR, foreground=FG_COLOR, bordercolor=FG_COLOR, relief=tk.SOLID, borderwidth=1)
style.configure('TLabelframe.Label', font=HACKER_FONT_BOLD, background=BG_COLOR, foreground=FG_COLOR_ACCENT)
style.configure('Horizontal.TProgressbar', troughcolor=PROGRESS_TROUGH_COLOR, background=PROGRESS_BAR_COLOR, thickness=15)


# --- Widgets (Kiểm tra lại checkbox_vars và check_all_toggle) ---
frame_input_main = ttk.Frame(window, padding=10) #... (Giữ nguyên)
frame_input_main.pack(pady=5, fill="x")
label_thu_muc_input = ttk.Label(frame_input_main, text="TARGET_FOLDER:")
label_thu_muc_input.pack(side=tk.LEFT, padx=(0,5))
entry_thu_muc_input = ttk.Entry(frame_input_main, width=50)
entry_thu_muc_input.pack(side=tk.LEFT, expand=True, fill="x")
btn_chon_thu_muc = ttk.Button(frame_input_main, text="Browse...", command=chon_thu_muc)
btn_chon_thu_muc.pack(side=tk.LEFT, padx=(5,0))


frame_loai = ttk.LabelFrame(window, text="FILTER_OPTIONS", padding=10) #... (Giữ nguyên)
frame_loai.pack(pady=10, padx=10, fill="x")

checkbox_vars = {} 
def create_checkbutton(parent, text, var_name_key):
    var = tk.BooleanVar()
    cb = ttk.Checkbutton(parent, text=text, variable=var)
    cb.pack(anchor="w", padx=5, pady=2)
    checkbox_vars[var_name_key] = var # Quan trọng: gán var vào dict
    return cb # Chỉ cần trả về widget để gán command nếu là 'all'

check_all_cb_widget = create_checkbutton(frame_loai, "ALL_DOMAINS (Defined Below)", "all")
checkbox_specific_widgets_map = {} # Map key to widget for check_all_toggle

checkbox_specific_widgets_map["yahoo"] = create_checkbutton(frame_loai, "Yahoo (.yahoo.com)", "yahoo")
checkbox_specific_widgets_map["gmail"] = create_checkbutton(frame_loai, "Google/Gmail (.google.com)", "gmail")
checkbox_specific_widgets_map["outlook"] = create_checkbutton(frame_loai, "Outlook/Hotmail (.outlook.com)", "outlook") # Bỏ .live.com ở đây để hotmail riêng
checkbox_specific_widgets_map["hotmail"] = create_checkbutton(frame_loai, "Hotmail (.live.com)", "hotmail") # Thêm hotmail riêng
checkbox_specific_widgets_map["facebook"] = create_checkbutton(frame_loai, "Facebook (.facebook.com)", "facebook")
checkbox_specific_widgets_map["instagram"] = create_checkbutton(frame_loai, "Instagram (.instagram.com)", "instagram")


def check_all_toggle():
    is_all = checkbox_vars["all"].get() 
    state = tk.DISABLED if is_all else tk.NORMAL
    if is_all:
        for name_key in checkbox_specific_widgets_map: 
            checkbox_vars[name_key].set(False) 
    for name_key, cb_widget_item in checkbox_specific_widgets_map.items(): 
        cb_widget_item.config(state=state)

check_all_cb_widget.config(command=check_all_toggle)
check_all_toggle() # Gọi lần đầu


frame_xoa = ttk.Frame(window, padding=(10,0,10,10)) #... (Giữ nguyên)
frame_xoa.pack(fill="x")
xoa_file_goc_var = tk.BooleanVar()
check_xoa_goc = ttk.Checkbutton(frame_xoa, text="DELETE_ORIGINAL_FILES (If cookies extracted & filtered)", variable=xoa_file_goc_var)
check_xoa_goc.pack(anchor="w", padx=5)

frame_controls_threads = ttk.Frame(window, padding=(10,5,10,0)) #... (Giữ nguyên)
frame_controls_threads.pack(fill="x")
label_so_luong = ttk.Label(frame_controls_threads, text="SỐ LUỒNG (1-50):")
label_so_luong.pack(side=tk.LEFT, padx=(0,5))
entry_so_luong = ttk.Entry(frame_controls_threads, width=5)
entry_so_luong.pack(side=tk.LEFT)
default_threads_suggestion = 4
try:
    cpu_c = os.cpu_count()
    if cpu_c: default_threads_suggestion = min(max(cpu_c, 2), 16)
except NotImplementedError: pass
entry_so_luong.insert(0, str(default_threads_suggestion)) 

frame_controls = ttk.Frame(window, padding=(10,5,10,10))  #... (Giữ nguyên)
frame_controls.pack()
btn_bat_dau = ttk.Button(frame_controls, text="START_SCAN", command=bat_dau_loc_thread, width=15)
btn_bat_dau.pack(side=tk.LEFT, padx=5)
btn_stop = ttk.Button(frame_controls, text="STOP_PROCESS", command=yeu_cau_dung, width=15, state=tk.DISABLED)
btn_stop.pack(side=tk.LEFT, padx=5)
btn_xem_output = ttk.Button(frame_controls, text="VIEW_OUTPUT", command=open_output_folder, width=15)
btn_xem_output.pack(side=tk.LEFT, padx=5)


frame_progress = ttk.Frame(window, padding=10) #... (Giữ nguyên)
frame_progress.pack(fill="x")
label_tien_trinh_file = ttk.Label(frame_progress, text="FILE_SCAN_PROGRESS (Reading source files):") # Đổi tên label
label_tien_trinh_file.pack(pady=(5,0), anchor="w")
progress_bar_files = ttk.Progressbar(frame_progress, orient=tk.HORIZONTAL, length=400, mode='determinate')
progress_bar_files.pack(pady=(0,5), fill="x", expand=True)

label_filter_write_progress = ttk.Label(frame_progress, text="FILTER_WRITE_PROGRESS (Processing source groups):") # Đổi tên label
label_filter_write_progress.pack(pady=(5,0), anchor="w")
progress_bar_filter_write = ttk.Progressbar(frame_progress, orient=tk.HORIZONTAL, length=400, mode='determinate') # Đổi tên biến progress bar
progress_bar_filter_write.pack(pady=(0,5), fill="x", expand=True)


label_output = ttk.Label(window, text="OUTPUT_LOG:") #... (Giữ nguyên)
label_output.pack(pady=(10,0), padx=10, anchor="w")
text_output = scrolledtext.ScrolledText(window, width=80, height=15, wrap=tk.WORD,
                                        bg=ENTRY_BG, fg=FG_COLOR, font=HACKER_FONT,
                                        insertbackground=FG_COLOR_ACCENT, relief=tk.SOLID, borderwidth=1,
                                        state=tk.DISABLED)
text_output.pack(pady=10, padx=10, fill="both", expand=True)

window.mainloop()
