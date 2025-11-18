# Free SSL Certificate Deployment with Certbot - Automated HTTPS Setup for Nginx

[![Shell Script Validation](https://github.com/haunchen/certbot-deploy/actions/workflows/validation.yml/badge.svg)](https://github.com/haunchen/certbot-deploy/actions/workflows/validation.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Bash](https://img.shields.io/badge/Made%20with-Bash-1f425f.svg)](https://www.gnu.org/software/bash/)

## 關於本專案 | About This Project

**Certbot Deploy** 是一個功能完整的自動化部署工具，專為在 Ubuntu 和 Debian Linux 系統上快速安裝配置免費 SSL/TLS 證書而設計。本專案使用 Let's Encrypt 提供的免費 SSL 證書服務，結合 Certbot ACME 客戶端，實現 Nginx Web 伺服器的一鍵 HTTPS 加密配置。

**Certbot Deploy** is a comprehensive automation tool designed for quick installation and configuration of free SSL/TLS certificates on Ubuntu and Debian Linux systems. This project leverages Let's Encrypt's free SSL certificate service combined with the Certbot ACME client to achieve one-click HTTPS encryption configuration for Nginx web servers.

### 為什麼選擇 Certbot Deploy？| Why Choose Certbot Deploy?

- **完全免費** - 使用 Let's Encrypt 提供的免費 SSL 證書，無需付費
- **自動化部署** - 一鍵完成從安裝到配置的全部流程
- **安全最佳實踐** - 遵循業界安全標準配置 SSL/TLS
- **開源透明** - MIT 授權，程式碼完全公開
- **持續維護** - 定期更新以支援最新的安全標準

- **Completely Free** - Uses Let's Encrypt's free SSL certificates, no payment required
- **Automated Deployment** - One-click completion of the entire process from installation to configuration
- **Security Best Practices** - Follows industry security standards for SSL/TLS configuration
- **Open Source** - MIT licensed, fully transparent codebase
- **Actively Maintained** - Regular updates to support the latest security standards

## 核心功能特點 | Key Features

### SSL/TLS 證書自動化管理

- ✅ **自動安裝 Certbot** - 一鍵安裝 Let's Encrypt 官方 ACME 客戶端及必要依賴套件
- ✅ **Nginx 自動配置** - 智能生成 Nginx SSL 配置文件，無需手動編輯
- ✅ **企業級安全配置** - 預設啟用現代 SSL/TLS 協議和安全標頭（HSTS、X-Frame-Options、CSP）
- ✅ **自動 HTTP 重定向** - 所有 HTTP 流量自動轉向 HTTPS 加密連接
- ✅ **智能錯誤處理** - 完整的錯誤檢查、驗證和自動回滾機制
- ✅ **配置清理功能** - 失敗部署自動清理，避免殘留配置文件

### Automated SSL/TLS Certificate Management

- ✅ **Automated Certbot Installation** - One-click installation of Let's Encrypt official ACME client and dependencies
- ✅ **Nginx Auto-Configuration** - Intelligently generates Nginx SSL configuration files without manual editing
- ✅ **Enterprise-Grade Security** - Pre-configured modern SSL/TLS protocols and security headers (HSTS, X-Frame-Options, CSP)
- ✅ **Automatic HTTP Redirection** - All HTTP traffic automatically redirected to HTTPS encrypted connections
- ✅ **Smart Error Handling** - Complete error checking, validation, and automatic rollback mechanisms
- ✅ **Configuration Cleanup** - Automatic cleanup of failed deployments to avoid residual configuration files

## 系統需求 | System Requirements

### 支援的作業系統 | Supported Operating Systems

本工具經過測試並完全支援以下 Linux 發行版：

This tool has been tested and fully supports the following Linux distributions:

- **Ubuntu** 18.04 LTS, 20.04 LTS, 22.04 LTS, 24.04 LTS
- **Debian** 9 (Stretch), 10 (Buster), 11 (Bullseye), 12 (Bookworm)

### 環境要求 | Environment Requirements

- **管理員權限** - Root 權限或具有 sudo 執行權限的使用者帳號
- **域名配置** - 已註冊並正確設定 DNS A 記錄指向您的伺服器 IP 位址
- **網路連接** - 伺服器能夠連接到網際網路以驗證域名所有權
- **防火牆設定** - 確保 TCP 端口 80 (HTTP) 和 443 (HTTPS) 對外開放

- **Administrator Privileges** - Root access or user account with sudo execution permissions
- **Domain Configuration** - Registered domain with DNS A record correctly pointing to your server IP address
- **Network Connection** - Server able to connect to the internet for domain ownership verification
- **Firewall Configuration** - Ensure TCP ports 80 (HTTP) and 443 (HTTPS) are open to the public

## 📋 完整文檔索引 | Complete Documentation Index

探索我們的完整文檔，了解如何充分利用 Certbot Deploy 的所有功能：

Explore our complete documentation to learn how to make full use of all Certbot Deploy features:

- **[快速開始指南 Quick Start Guide](QUICKSTART.md)** - 新手友好的逐步安裝教學，5 分鐘完成 SSL 配置
- **[Nginx 配置範例 Configuration Examples](examples/)** - 包含靜態網站、PHP、Node.js 等多種應用場景的實用配置模板
- **[貢獻指南 Contributing Guide](CONTRIBUTING.md)** - 了解如何為開源社群貢獻程式碼或回報問題
- **[安全政策 Security Policy](SECURITY.md)** - 負責任的安全漏洞披露流程和聯絡方式
- **[版本變更日誌 Changelog](CHANGELOG.md)** - 詳細的功能更新、錯誤修復和版本發布歷史記錄

## 🚀 快速開始 - 三分鐘完成 SSL 部署 | Quick Start - SSL Deployment in 3 Minutes

### 安裝方法一：一鍵自動部署 | Method 1: One-Click Automated Deployment

最快速的方式，適合想要立即啟用 HTTPS 的用戶：

The fastest way, ideal for users who want to enable HTTPS immediately:

```bash
# 步驟 1：下載 Certbot Deploy 專案 | Step 1: Download Certbot Deploy
git clone https://github.com/haunchen/certbot-deploy.git
cd certbot-deploy

# 步驟 2：一次性完成 Certbot 安裝和 SSL 證書部署 | Step 2: Complete Certbot installation and SSL certificate deployment
sudo ./install.sh && sudo ./deploy.sh your-domain.com
```

### 安裝方法二：分步執行（建議）| Method 2: Step-by-Step Execution (Recommended)

更細緻的控制流程，適合需要自訂配置的進階用戶：

More granular control flow, suitable for advanced users who need custom configuration:

#### 第一步：安裝 Certbot 和 Nginx | Step 1: Install Certbot and Nginx

運行自動化安裝腳本，配置完整的 SSL 證書環境：

Run the automated installation script to configure the complete SSL certificate environment:

```bash
sudo ./install.sh
```

**安裝腳本執行內容 | Installation Script Actions:**
- 🔄 更新 Ubuntu/Debian 系統套件索引 (apt update)
- 📦 安裝 Python 3、Python venv 虛擬環境及必要依賴套件
- 🌐 安裝並啟動 Nginx Web 伺服器
- 🔐 在獨立虛擬環境中安裝 Certbot ACME 客戶端
- 🔗 建立 Certbot 系統全域可執行符號連結

#### 第二步：部署 Let's Encrypt SSL 證書 | Step 2: Deploy Let's Encrypt SSL Certificate

為您的網域名稱自動申請並配置免費 SSL/TLS 證書：

Automatically apply for and configure free SSL/TLS certificates for your domain name:

```bash
sudo ./deploy.sh your-domain.com
```

**部署腳本執行內容 | Deployment Script Actions:**
- ✅ 驗證域名格式的合法性和正確性
- 🔍 檢查 Nginx 和 Certbot 服務運行狀態
- 📜 向 Let's Encrypt CA 申請免費 SSL 證書
- ⚙️ 自動生成優化的 Nginx SSL/TLS 安全配置
- 🔄 測試配置正確性並平滑重載 Nginx 服務

## 💡 實際使用範例 | Real-World Usage Examples

### 常見應用場景 | Common Use Cases

```bash
# 範例 1：為主網站部署 SSL 證書 | Example 1: Deploy SSL for main website
sudo ./install.sh
sudo ./deploy.sh www.example.com

# 範例 2：為部落格子網域部署 SSL | Example 2: Deploy SSL for blog subdomain
sudo ./deploy.sh blog.example.com

# 範例 3：為 API 服務部署 SSL | Example 3: Deploy SSL for API service
sudo ./deploy.sh api.example.com

# 範例 4：為多個網域同時部署（多站點配置）| Example 4: Deploy for multiple domains (multi-site)
sudo ./deploy.sh site1.example.com
sudo ./deploy.sh site2.example.com
sudo ./deploy.sh site3.example.com
```

## 🧪 SSL 配置測試和驗證 | SSL Configuration Testing and Validation

### 自動化測試工具 | Automated Testing Tool

部署完成後，使用我們提供的綜合測試腳本來驗證 SSL/TLS 配置的正確性和安全性：

After deployment, use our comprehensive test script to validate the correctness and security of your SSL/TLS configuration:

```bash
./test-ssl.sh your-domain.com
```

### 測試項目清單 | Testing Checklist

此測試腳本會執行以下完整檢查：

This test script performs the following comprehensive checks:

- ✅ **DNS 域名解析** - 驗證域名是否正確解析到伺服器 IP
- ✅ **網路端口連通性** - 檢查 80 (HTTP) 和 443 (HTTPS) 端口是否可訪問
- ✅ **HTTP 自動重定向** - 確認 HTTP 流量正確轉向 HTTPS
- ✅ **SSL 證書有效性** - 驗證證書簽發機構、有效期限和域名匹配
- ✅ **HTTPS 加密連接** - 測試 SSL/TLS 握手和加密連接
- ✅ **安全標頭配置** - 檢查 HSTS、X-Frame-Options、CSP 等安全標頭
- ✅ **Nginx 配置語法** - 驗證 Nginx 配置文件語法正確性

### 線上 SSL 安全評級 | Online SSL Security Rating

獲得第三方權威機構的 SSL 安全評級：

Get SSL security ratings from authoritative third-party organizations:

- **[SSL Labs Server Test](https://www.ssllabs.com/ssltest/)** - 業界標準的 SSL 配置檢測工具，提供詳細的安全評分（目標：A+ 評級）
- **[Security Headers](https://securityheaders.com/)** - 檢查 HTTP 安全標頭配置完整性

## 📁 專案結構

```
certbot-deploy/
├── install.sh              # Certbot 安裝腳本
├── deploy.sh               # SSL 部署腳本  
├── test-ssl.sh             # SSL 測試腳本
├── QUICKSTART.md           # 快速開始指南
├── examples/               # 配置範例
│   ├── basic-site.conf     # 靜態網站配置
│   ├── php-site.conf       # PHP 應用配置
│   └── nodejs-app.conf     # Node.js 應用配置
├── .github/                # GitHub 配置
│   ├── workflows/          # CI/CD 工作流程
│   └── ISSUE_TEMPLATE/     # Issue 模板
└── docs/                   # 文檔
```

## 生成的 Nginx 配置

腳本會自動生成包含以下功能的 Nginx 配置：

- HTTP 到 HTTPS 自動重定向
- 現代 SSL 配置
- 安全標頭（X-Frame-Options, XSS Protection 等）
- 訪問和錯誤日誌
- Let's Encrypt 推薦的 SSL 設定

配置文件位置：
- 主配置：`/etc/nginx/sites-available/your-domain.com`
- 符號連結：`/etc/nginx/sites-enabled/your-domain.com`

## 🔄 SSL 證書自動續期配置 | Automatic SSL Certificate Renewal Configuration

### 為什麼需要自動續期？| Why Automatic Renewal is Needed

Let's Encrypt 提供的免費 SSL 證書有效期為 **90 天**。為確保網站持續提供 HTTPS 加密服務而不中斷，建議配置自動續期機制。

Let's Encrypt free SSL certificates are valid for **90 days**. To ensure your website continues to provide HTTPS encryption services without interruption, it is recommended to configure automatic renewal.

### 配置 Cron 自動任務 | Configure Cron Automatic Task

使用 Linux cron 排程工具設定每日自動檢查並更新即將到期的證書：

Use Linux cron scheduler to set up daily automatic checks and renewal of expiring certificates:

```bash
# 編輯 root 使用者的 crontab 排程表 | Edit root user's crontab schedule
sudo crontab -e

# 添加以下任務（每天中午 12 點和午夜 0 點各檢查一次）
# Add the following tasks (check once at noon and midnight daily)
0 12 * * * /usr/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"
0 0 * * * /usr/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"
```

### Systemd Timer 替代方案（推薦）| Systemd Timer Alternative (Recommended)

現代 Linux 發行版建議使用 systemd timer 替代 cron：

Modern Linux distributions recommend using systemd timer instead of cron:

```bash
# 檢查 Certbot 續期服務狀態 | Check Certbot renewal service status
sudo systemctl status certbot.timer

# 啟用自動續期計時器 | Enable automatic renewal timer
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer

# 手動測試續期流程（不會實際更新）| Manual test renewal process (dry run)
sudo certbot renew --dry-run
```

## 🔧 故障排除和常見問題解答 | Troubleshooting and FAQ

### ❓ 常見問題與解決方案 | Common Issues and Solutions

#### 問題 1：域名所有權驗證失敗 | Issue 1: Domain Ownership Validation Failed

**錯誤訊息：** "Failed to verify domain ownership" 或 "Domain validation failed"

**解決步驟 | Solution Steps:**

1. **檢查 DNS 設定** - 確認域名的 A 記錄已正確指向伺服器的公開 IP 位址
   ```bash
   # 驗證 DNS 解析 | Verify DNS resolution
   dig +short your-domain.com
   nslookup your-domain.com
   ```

2. **防火牆規則檢查** - 確保 TCP 端口 80 和 443 已對外開放
   ```bash
   # Ubuntu/Debian 使用 UFW | Using UFW on Ubuntu/Debian
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw status
   ```

3. **Nginx 服務狀態** - 確認 Nginx 正常運行並監聽正確端口
   ```bash
   # 檢查 Nginx 狀態 | Check Nginx status
   sudo systemctl status nginx
   sudo netstat -tlnp | grep nginx
   ```

#### 問題 2：Nginx 配置測試失敗 | Issue 2: Nginx Configuration Test Failed

**錯誤訊息：** "nginx: configuration file test failed"

**解決步驟 | Solution Steps:**

```bash
# 1. 檢查 Nginx 配置語法錯誤 | Check Nginx configuration syntax errors
sudo nginx -t

# 2. 查看詳細錯誤日誌 | View detailed error logs
sudo journalctl -u nginx -n 50 --no-pager

# 3. 檢查 Nginx 錯誤日誌文件 | Check Nginx error log file
sudo tail -f /var/log/nginx/error.log

# 4. 驗證配置文件權限 | Verify configuration file permissions
ls -la /etc/nginx/sites-available/
ls -la /etc/nginx/sites-enabled/
```

#### 問題 3：SSL 證書文件不存在或路徑錯誤 | Issue 3: SSL Certificate Files Missing or Path Error

**錯誤訊息：** "Certificate not found" 或 "No such file or directory"

**解決步驟 | Solution Steps:**

```bash
# 1. 列出已安裝的所有證書 | List all installed certificates
sudo certbot certificates

# 2. 手動重新申請證書 | Manually re-apply for certificate
sudo certbot certonly --nginx -d your-domain.com

# 3. 檢查 Let's Encrypt 詳細日誌 | Check Let's Encrypt detailed logs
sudo cat /var/log/letsencrypt/letsencrypt.log

# 4. 驗證證書文件是否存在 | Verify certificate files exist
ls -la /etc/letsencrypt/live/your-domain.com/
```

#### 問題 4：證書已過期或即將過期 | Issue 4: Certificate Expired or About to Expire

**解決步驟 | Solution Steps:**

```bash
# 1. 立即強制更新證書 | Force renew certificate immediately
sudo certbot renew --force-renewal

# 2. 測試續期流程（模擬模式）| Test renewal process (dry run)
sudo certbot renew --dry-run

# 3. 檢查證書有效期限 | Check certificate expiration date
sudo certbot certificates
```

### 🔍 手動診斷工具 | Manual Diagnostic Tools

#### SSL 證書詳細檢查 | Detailed SSL Certificate Inspection

```bash
# 查看證書完整資訊（簽發機構、有效期、域名）
# View complete certificate information (issuer, validity, domain)
openssl x509 -in /etc/letsencrypt/live/your-domain.com/cert.pem -text -noout

# 檢查證書鏈完整性 | Check certificate chain integrity
openssl verify -CAfile /etc/letsencrypt/live/your-domain.com/chain.pem \
               /etc/letsencrypt/live/your-domain.com/cert.pem

# 測試 SSL 握手連接 | Test SSL handshake connection
openssl s_client -connect your-domain.com:443 -servername your-domain.com
```

#### Nginx 配置驗證 | Nginx Configuration Validation

```bash
# 測試配置正確性 | Test configuration correctness
sudo nginx -t

# 重載配置（不中斷服務）| Reload configuration (no service interruption)
sudo systemctl reload nginx

# 完全重啟 Nginx | Complete Nginx restart
sudo systemctl restart nginx

# 查看 Nginx 詳細狀態 | View detailed Nginx status
sudo systemctl status nginx -l
```

## 🔒 安全性最佳實踐和注意事項 | Security Best Practices and Considerations

### 權限和訪問控制 | Permissions and Access Control

- **Root 權限管理** - 部署腳本需要以 root 身份執行或使用 sudo，請確保只有信任的管理員有執行權限
- **文件權限檢查** - 定期檢查 `/etc/letsencrypt/` 目錄的權限，確保私鑰文件不被未授權訪問
  ```bash
  # 檢查證書目錄權限 | Check certificate directory permissions
  ls -la /etc/letsencrypt/live/
  ls -la /etc/letsencrypt/archive/
  ```

### 部署前測試 | Pre-Deployment Testing

- **測試環境驗證** - 強烈建議先在測試環境或開發伺服器上執行腳本，確認流程無誤後再部署到生產環境
- **備份策略** - 在執行任何 SSL 配置變更前，先備份現有的 Nginx 配置檔案
  ```bash
  # 備份 Nginx 配置 | Backup Nginx configuration
  sudo cp -r /etc/nginx /etc/nginx.backup.$(date +%Y%m%d)
  ```

### 持續監控 | Continuous Monitoring

- **證書到期監控** - 設定告警機制，在證書到期前 30 天發送通知
- **日誌審查** - 定期檢查 `/var/log/letsencrypt/letsencrypt.log` 以確保續期正常執行
- **安全更新** - 保持 Certbot、Nginx 和作業系統套件更新到最新版本
  ```bash
  # 檢查可用更新 | Check available updates
  sudo apt update && sudo apt list --upgradable
  ```

### 最佳安全配置 | Optimal Security Configuration

- **TLS 版本** - 本專案預設僅啟用 TLS 1.2 和 TLS 1.3，停用過時的 SSL 2.0/3.0 和 TLS 1.0/1.1
- **加密套件** - 使用 Mozilla 現代加密套件建議，確保強加密演算法
- **HSTS 標頭** - 自動配置 HTTP Strict Transport Security 標頭，防止中間人攻擊

## 貢獻

歡迎提交 Issue 和 Pull Request 來改進這個專案！請先閱讀我們的 [貢獻指南](CONTRIBUTING.md)。

### 開發者

- 檢查程式碼風格：我們使用 ShellCheck 進行靜態分析
- 測試：請在 Ubuntu/Debian 環境中測試您的修改
- 文檔：更新相關文檔

## 版本歷史

查看 [CHANGELOG.md](CHANGELOG.md) 了解詳細的版本歷史。

## 安全性

如果您發現安全問題，請查看我們的 [安全政策](SECURITY.md)。

## 授權

本專案使用 MIT 授權 - 查看 [LICENSE](LICENSE) 文件了解詳情。

## 致謝

- [Let's Encrypt](https://letsencrypt.org/) - 提供免費 SSL 證書
- [Certbot](https://certbot.eff.org/) - 優秀的 ACME 客戶端
- [Nginx](https://nginx.org/) - 高性能 web 伺服器

## 作者

👨‍💻 **Frank Chen (haunchen)**

- 🌐 部落格：[https://blog.frankchen.tw](https://blog.frankchen.tw)
- 💻 GitHub：[@haunchen](https://github.com/haunchen)

## 星星歷史

[![Star History Chart](https://api.star-history.com/svg?repos=haunchen/certbot-deploy&type=Date)](https://star-history.com/#haunchen/certbot-deploy&Date)

---

**⭐ 如果這個專案對您有幫助，請給它一個星星！**

## ❓ 常見問題集 (FAQ) | Frequently Asked Questions

### Q1: Let's Encrypt SSL 證書真的完全免費嗎？| Is Let's Encrypt SSL Certificate Really Completely Free?

**A:** 是的，Let's Encrypt 提供的 SSL/TLS 證書 100% 免費，無需任何付費。Let's Encrypt 是由網際網路安全研究組織 (ISRG) 運營的非營利憑證頒發機構 (CA)，旨在讓所有網站都能使用 HTTPS 加密。

**A:** Yes, SSL/TLS certificates provided by Let's Encrypt are 100% free with no payment required. Let's Encrypt is a non-profit Certificate Authority (CA) operated by the Internet Security Research Group (ISRG), aiming to enable HTTPS encryption for all websites.

### Q2: 免費 SSL 證書和付費證書有什麼差別？| What's the Difference Between Free and Paid SSL Certificates?

**A:** 在加密強度和安全性方面，Let's Encrypt 證書與商業付費證書完全相同，都使用業界標準的 2048 位元或更高強度的加密。主要差異在於：
- **驗證等級**：Let's Encrypt 提供域名驗證 (DV)，而付費證書可能提供組織驗證 (OV) 或延伸驗證 (EV)
- **有效期限**：Let's Encrypt 證書有效期為 90 天（可自動續期），付費證書通常為 1-2 年
- **保險賠償**：某些付費證書提供錯誤簽發的保險賠償
- **客戶支援**：付費證書通常包含電話或即時客服支援

**A:** In terms of encryption strength and security, Let's Encrypt certificates are identical to commercial paid certificates, both using industry-standard 2048-bit or higher encryption. Main differences include:
- **Validation Level**: Let's Encrypt provides Domain Validation (DV), while paid certificates may offer Organization Validation (OV) or Extended Validation (EV)
- **Validity Period**: Let's Encrypt certificates are valid for 90 days (auto-renewable), paid certificates typically 1-2 years
- **Insurance Coverage**: Some paid certificates include insurance for mis-issuance
- **Customer Support**: Paid certificates usually include phone or live chat support

### Q3: 為什麼 Let's Encrypt 證書只有 90 天有效期？| Why Do Let's Encrypt Certificates Only Have a 90-Day Validity?

**A:** 較短的有效期能提供更好的安全性：
1. **降低私鑰外洩風險** - 即使私鑰被竊取，影響時間也較短
2. **鼓勵自動化** - 促使管理員採用自動化續期機制
3. **快速撤銷** - 問題證書能更快自然過期

本專案已內建自動續期配置指南，無需手動更新證書。

**A:** Shorter validity provides better security:
1. **Reduced Private Key Exposure Risk** - Even if a private key is stolen, the impact period is shorter
2. **Encourages Automation** - Motivates administrators to adopt automated renewal mechanisms
3. **Faster Revocation** - Problem certificates expire naturally faster

This project includes built-in automatic renewal configuration guide, no manual certificate updates needed.

### Q4: 可以為多個子網域申請 SSL 證書嗎？| Can I Apply for SSL Certificates for Multiple Subdomains?

**A:** 可以！有兩種方式：
1. **分別申請** - 為每個子網域獨立運行部署腳本
   ```bash
   sudo ./deploy.sh www.example.com
   sudo ./deploy.sh blog.example.com
   sudo ./deploy.sh api.example.com
   ```
2. **萬用字元證書** - 使用 DNS 驗證方式申請 `*.example.com` 萬用字元證書（需手動配置 DNS TXT 記錄）

**A:** Yes! Two methods:
1. **Individual Certificates** - Run deployment script independently for each subdomain
2. **Wildcard Certificate** - Use DNS validation to apply for `*.example.com` wildcard certificate (requires manual DNS TXT record configuration)

### Q5: 如果部署失敗了怎麼辦？| What If Deployment Fails?

**A:** 腳本內建自動回滾機制。如果部署失敗：
1. 會自動清理失敗的 Nginx 配置檔案
2. 不會影響現有的網站運作
3. 可以查看詳細錯誤訊息並根據故障排除部分解決
4. 修正問題後可以重新執行部署腳本

**A:** The script has built-in automatic rollback. If deployment fails:
1. Automatically cleans up failed Nginx configuration files
2. Won't affect existing website operations
3. Can view detailed error messages and resolve according to troubleshooting section
4. Can re-run deployment script after fixing issues

### Q6: 這個工具支援哪些 Web 伺服器？| Which Web Servers Does This Tool Support?

**A:** 目前專為 **Nginx** Web 伺服器設計和優化。如果您使用 Apache、Caddy 或其他 Web 伺服器，建議參考 [Certbot 官方文檔](https://certbot.eff.org/) 的對應指南。

**A:** Currently designed and optimized for **Nginx** web server. If you use Apache, Caddy, or other web servers, please refer to the corresponding guides in [Certbot Official Documentation](https://certbot.eff.org/).

### Q7: SSL 證書會自動續期嗎？| Do SSL Certificates Renew Automatically?

**A:** 需要手動配置自動續期機制。請參考本文檔的「[SSL 證書自動續期配置](#-ssl-證書自動續期配置--automatic-ssl-certificate-renewal-configuration)」章節，使用 cron 或 systemd timer 設定定期續期任務。配置完成後，證書將在到期前自動更新。

**A:** Automatic renewal mechanism needs to be manually configured. Please refer to the "[Automatic SSL Certificate Renewal Configuration](#-ssl-證書自動續期配置--automatic-ssl-certificate-renewal-configuration)" section in this documentation to set up periodic renewal tasks using cron or systemd timer. Once configured, certificates will automatically renew before expiration.

### Q8: 如何驗證 SSL 證書已正確安裝？| How to Verify SSL Certificate Is Correctly Installed?

**A:** 使用以下方法驗證：
1. **內建測試腳本**：`./test-ssl.sh your-domain.com`
2. **瀏覽器檢查**：訪問 `https://your-domain.com`，點擊網址列的鎖頭圖示查看證書資訊
3. **線上檢測工具**：
   - [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - 專業的 SSL 配置分析（推薦 A+ 評級）
   - [Why No Padlock?](https://www.whynopadlock.com/) - 診斷 HTTPS 問題
4. **命令列工具**：`openssl s_client -connect your-domain.com:443 -servername your-domain.com`

**A:** Verify using the following methods:
1. **Built-in Test Script**: `./test-ssl.sh your-domain.com`
2. **Browser Check**: Visit `https://your-domain.com`, click the padlock icon in the address bar to view certificate information
3. **Online Testing Tools**:
   - [SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - Professional SSL configuration analysis (A+ rating recommended)
   - [Why No Padlock?](https://www.whynopadlock.com/) - Diagnose HTTPS issues
4. **Command Line Tool**: `openssl s_client -connect your-domain.com:443 -servername your-domain.com`

## 📚 相關資源和延伸閱讀 | Related Resources and Further Reading

### 官方文檔 | Official Documentation

- **[Let's Encrypt 官網](https://letsencrypt.org/)** - 免費 SSL 證書頒發機構官方網站
- **[Certbot 官方文檔](https://certbot.eff.org/)** - Certbot ACME 客戶端完整使用手冊
- **[Nginx SSL 配置指南](https://nginx.org/en/docs/http/configuring_https_servers.html)** - Nginx 官方 HTTPS 伺服器配置文檔

### 安全性最佳實踐 | Security Best Practices

- **[Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)** - Mozilla 提供的 SSL/TLS 配置生成器
- **[OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html)** - OWASP 傳輸層保護指南
- **[cipherli.st](https://cipherli.st/)** - 強加密套件配置建議

### 線上測試工具 | Online Testing Tools

- **[SSL Labs Server Test](https://www.ssllabs.com/ssltest/)** - 業界標準 SSL 配置測試（免費）
- **[Security Headers](https://securityheaders.com/)** - HTTP 安全標頭檢測工具
- **[Certificate Transparency Search](https://crt.sh/)** - 證書透明度日誌查詢
- **[ImmuniWeb SSL Test](https://www.immuniweb.com/ssl/)** - 全面的 SSL/TLS 安全掃描

---

# English Version

A simple and easy-to-use script collection for installing Certbot and automatically deploying Let's Encrypt SSL certificates to Nginx on Ubuntu/Debian systems.

## Features

- ✅ Automatic Certbot and dependency installation
- ✅ Nginx automatic configuration support
- ✅ Secure SSL configuration (including security headers)
- ✅ Automatic HTTP to HTTPS redirection
- ✅ Complete error checking and validation
- ✅ Failed configuration cleanup

## System Requirements

- Ubuntu 18.04+ or Debian 9+
- Root privileges or sudo access
- Configured domain pointing to server
- Open ports 80 and 443

## 📋 Documentation Index

- [Quick Start Guide](QUICKSTART.md) - Step-by-step detailed installation guide
- [Configuration Examples](examples/) - Nginx configuration examples for various purposes
- [Contributing Guide](CONTRIBUTING.md) - How to participate in project development
- [Security Policy](SECURITY.md) - Security issue reporting guide
- [Changelog](CHANGELOG.md) - Version update history

## 🚀 Quick Start

### Method 1: One-Click Deployment
```bash
# Download project
git clone https://github.com/haunchen/certbot-deploy.git
cd certbot-deploy

# Complete installation and deployment in one go
sudo ./install.sh && sudo ./deploy.sh your-domain.com
```

### Method 2: Step-by-Step Execution

#### 1. Install Certbot

First run the installation script to install Certbot and Nginx:

```bash
sudo ./install.sh
```

This script will:
- Update system package list
- Install Python3, venv and other necessary dependencies
- Install Nginx
- Install Certbot in a virtual environment
- Create global symbolic link for Certbot

#### 2. Deploy SSL Certificate

After installation, deploy SSL certificate for your domain:

```bash
sudo ./deploy.sh your-domain.com
```

This script will:
- Validate domain format
- Check if Nginx and Certbot are running properly
- Obtain Let's Encrypt SSL certificate
- Create optimized Nginx configuration
- Test and reload Nginx configuration

## Usage Examples

```bash
# Install Certbot
sudo ./install.sh

# Deploy SSL for www.example.com
sudo ./deploy.sh www.example.com

# Deploy SSL for blog.example.com
sudo ./deploy.sh blog.example.com
```

## 🧪 Testing and Validation

After deployment, use our provided test script to validate SSL configuration:

```bash
./test-ssl.sh your-domain.com
```

This script checks:
- DNS resolution
- Port connectivity
- HTTP redirection
- SSL certificate validity
- HTTPS connection
- Security headers
- Nginx configuration

## 📁 Project Structure

```
certbot-deploy/
├── install.sh              # Certbot installation script
├── deploy.sh               # SSL deployment script
├── test-ssl.sh             # SSL testing script
├── QUICKSTART.md           # Quick start guide
├── examples/               # Configuration examples
│   ├── basic-site.conf     # Static website configuration
│   ├── php-site.conf       # PHP application configuration
│   └── nodejs-app.conf     # Node.js application configuration
├── .github/                # GitHub configuration
│   ├── workflows/          # CI/CD workflows
│   └── ISSUE_TEMPLATE/     # Issue templates
└── docs/                   # Documentation
```

## Generated Nginx Configuration

The script automatically generates Nginx configuration with the following features:

- Automatic HTTP to HTTPS redirection
- Modern SSL configuration
- Security headers (X-Frame-Options, XSS Protection, etc.)
- Access and error logs
- Let's Encrypt recommended SSL settings

Configuration file locations:
- Main configuration: `/etc/nginx/sites-available/your-domain.com`
- Symbolic link: `/etc/nginx/sites-enabled/your-domain.com`

## Automatic Certificate Renewal

Let's Encrypt certificates expire every 90 days. You can set up cron jobs for automatic renewal:

```bash
# Edit crontab
sudo crontab -e

# Add the following lines (check twice daily)
0 12 * * * /usr/bin/certbot renew --quiet
0 0 * * * /usr/bin/certbot renew --quiet
```

## Troubleshooting

### Common Issues

1. **Domain validation failed**
   - Ensure domain points to your server
   - Check firewall settings (ports 80 and 443 must be open)
   - Confirm Nginx is running

2. **Nginx configuration test failed**
   - Check syntax errors: `sudo nginx -t`
   - View error logs: `sudo journalctl -u nginx`

3. **Certificate files do not exist**
   - Re-run certbot: `sudo certbot certonly --nginx -d your-domain.com`
   - Check Let's Encrypt logs: `sudo cat /var/log/letsencrypt/letsencrypt.log`

### Manual Certificate Verification

```bash
# Check certificate status
sudo certbot certificates

# Test certificate renewal (dry run)
sudo certbot renew --dry-run

# View certificate details
openssl x509 -in /etc/letsencrypt/live/your-domain.com/cert.pem -text -noout
```

## Security Considerations

- Scripts require root privileges to run
- Recommended to test in test environment first
- Regularly backup your Nginx configuration
- Monitor certificate expiration dates

## Contributing

Welcome to submit Issues and Pull Requests to improve this project! Please read our [Contributing Guide](CONTRIBUTING.md) first.

### For Developers

- Code style check: We use ShellCheck for static analysis
- Testing: Please test your changes in Ubuntu/Debian environment
- Documentation: Update relevant documentation

## Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

## Security

If you discover security issues, please see our [Security Policy](SECURITY.md).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Let's Encrypt](https://letsencrypt.org/) - Providing free SSL certificates
- [Certbot](https://certbot.eff.org/) - Excellent ACME client
- [Nginx](https://nginx.org/) - High-performance web server

## Author

👨‍💻 **Frank Chen (haunchen)**

- 🌐 Blog: [https://blog.frankchen.tw](https://blog.frankchen.tw)
- 💻 GitHub: [@haunchen](https://github.com/haunchen)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=haunchen/certbot-deploy&type=Date)](https://star-history.com/#haunchen/certbot-deploy&Date)

---

**⭐ If this project helps you, please give it a star!**

## Related Resources

- [Let's Encrypt Official Website](https://letsencrypt.org/)
- [Certbot Documentation](https://certbot.eff.org/)
- [Nginx SSL Configuration Guide](https://nginx.org/en/docs/http/configuring_https_servers.html)
