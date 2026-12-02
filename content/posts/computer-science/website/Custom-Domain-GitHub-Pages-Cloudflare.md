+++
title = "用 Cloudflare 把自訂網域接到 GitHub Pages"
date = 2026-12-01 12:08:00
draft = false
categories = ["Computer Science", "Website"]
+++

這篇整理把自訂網域接到 **GitHub Pages**（以 Hugo 網站、用 GitHub Actions 部署為例）的步驟，DNS 交給 **Cloudflare** 管理。部署流程本身可以參考 [GitHub Actions CI/CD 實作](/posts/github-actions-ci-cd-practice/)。下面用 `example.com` 代表你的網域、`<帳號>` 代表 GitHub 帳號。

{{% callout "info" %}}
整體流程：**Cloudflare 加入網域 → 設定 DNS 紀錄 → 註冊商改 nameserver → GitHub 設定 Custom domain → 開啟 HTTPS → 重新部署**。

三個角色分工：

| 角色 | 負責 |
| --- | --- |
| 網域註冊商 | 網域的所有權，以及「DNS 由誰管」（nameserver） |
| DNS（Cloudflare） | 網域要指到哪裡（A / CNAME 紀錄） |
| GitHub Pages | 實際放網站，並幫網域簽 HTTPS 憑證 |
{{% /callout %}}

# 一、在 Cloudflare 加入網域

1. 登入 Cloudflare，在首頁的 **Add a domain** 輸入網域。

   ![Cloudflare 首頁的 Add a domain](/img/posts/cf-add-domain.png)

2. 在「連接您的網域」頁面確認網域名稱。下面的 **AI Search、代理與訓練原則**不影響網站運作，照自己的偏好設定即可（例如不想讓內容被拿去訓練 AI，就把「訓練」改成封鎖）。**匯入 DNS 記錄**保持「自動」，按 **繼續**。

   ![Cloudflare 的連接您的網域頁面](/img/posts/cf-connect-domain.png)

3. 方案選最左邊的**免費（Free）**，按它下面的「選取方案」就夠了（中間藍色按鈕是付費的 Pro，不要按錯）。

   ![Cloudflare 方案選擇頁](/img/posts/cf-plan.png)

4. Cloudflare 會自動掃描網域現有的 DNS 紀錄並匯入。

{{% callout "warning" %}}
剛註冊的網域，註冊商通常會預設一組**停放頁（parking）**紀錄（指向註冊商自己的 IP 或主機名稱）。這些匯入後要**全部刪掉**，否則會和 GitHub 的紀錄衝突。
{{% /callout %}}

# 二、設定 DNS 紀錄

在 Cloudflare 的 **DNS → Records** 新增下面五筆：

| 類型 | 名稱 | 內容 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<帳號>.github.io` |

- 四個 A 紀錄是 GitHub Pages 的 IP，讓根網域（apex）`example.com` 指到 GitHub。
- `www` 用 CNAME 指到自己的 `<帳號>.github.io`（不用加 repo 名稱）。GitHub 會自動把 `www.example.com` 轉到 `example.com`。
- 想支援 IPv6 的話，可以再加四筆 AAAA：`2606:50c0:8000::153`、`2606:50c0:8001::153`、`2606:50c0:8002::153`、`2606:50c0:8003::153`。

設定完成後應該長這樣：五筆紀錄，Proxy 狀態都是灰色雲朵的「僅 DNS」，TTL 顯示「1」代表自動。

![設定完成的 DNS 紀錄](/img/posts/cf-dns-records.png)

{{% callout "danger" %}}
這幾筆的 **Proxy status 一定要先設成 DNS only（灰色雲朵）**。

如果開成 Proxied（橘色雲朵），外界查到的會是 Cloudflare 的 IP，不是 GitHub 的。GitHub 會因此判定 DNS 設定錯誤，也**無法簽發 HTTPS 憑證**。等 GitHub 的 HTTPS 都正常之後，想用 Cloudflare 的代理再打開，並把 SSL/TLS 模式設成 **Full (strict)**，否則會出現無限轉址。
{{% /callout %}}

按「繼續以啟用」時，Cloudflare 會跳出提示說網域「未受到完整保護」，這只是在推薦開啟 Proxy，按 **稍後執行** 即可。

![Cloudflare 未受到完整保護的提示](/img/posts/cf-proxy-dialog.png)

# 三、在註冊商改 nameserver

Cloudflare 加入網域的最後一步，會指定兩個 nameserver，長得像 `xxx.ns.cloudflare.com`。

![Cloudflare 指定的 nameserver](/img/posts/cf-nameservers.png)

到網域註冊商的管理頁面，找到 **Nameservers** 設定，把原本的 nameserver 換成 Cloudflare 給的兩個。存好之後回到 Cloudflare 按「**我已更新我的名稱伺服器**」，接著等網域狀態變成 **Active**，通常幾分鐘到幾小時（可以按「立即檢查名稱伺服器」加快確認，完成時 Cloudflare 會寄信通知）。

生效後，Cloudflare 的概觀頁會顯示「您的網域現在受到 Cloudflare 保護」。這裡寫的「通過 Proxy 處理」是通用說明，紀錄維持「僅 DNS」即可。

![Cloudflare 顯示網域已生效](/img/posts/cf-active.png)

{{% callout "warning" %}}
如果網域曾經過期後重新註冊，nameserver 會被重設回註冊商的預設值，Cloudflare 那邊的網域也可能已經被移除。這時候 Cloudflare 上的設定完全沒有作用，要重新做一次第一到三步。
{{% /callout %}}

可以用 `dig` 確認有沒有生效：

```bash
dig +short NS example.com      # 應該看到 xxx.ns.cloudflare.com
dig +short example.com         # 應該看到 185.199.108~111.153
dig +short www.example.com     # 應該看到 <帳號>.github.io 和上面的 IP
```

本機或學校的 DNS 有快取時，可以改用 DNS-over-HTTPS 從外部查：

```bash
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=example.com&type=A'
```

# 四、在 GitHub 設定 Custom domain

打開網站的 repo → **Settings → Pages → Custom domain**，填入網域，按 **Save**。GitHub 會開始檢查 DNS；如果剛改完 DNS 還沒生效，等一段時間後按 **Check again**。

通過後會顯示 **DNS check successful**。這時 **Enforce HTTPS** 還是灰色不能勾，因為憑證還在申請中。

![GitHub Pages 的 Custom domain 設定](/img/posts/gh-pages-domain.png)

{{% callout "info" %}}
用 **GitHub Actions** 部署時，Custom domain 只要在 Settings 設定，**不需要**在 repo 裡放 `CNAME` 檔。`CNAME` 檔只有「從分支部署（Deploy from a branch）」才需要。

另外，同一個網域只能掛在一個 repo 的 Pages 上。如果其他 repo 已經用了這個網域，要先到那個 repo 的 Pages 設定把它移除。
{{% /callout %}}

## 驗證網域（建議）

這一步不是必要的，但建議做：驗證過後，只有你的帳號能把這個網域掛到 GitHub Pages 上，就算之後網域設定出錯，別人也沒辦法搶走。

1. 到 GitHub 右上角頭像 → **Settings → Pages**（帳號的設定，不是 repo 的），按 **Add a domain**，輸入 `example.com`，按 **Add domain**。
2. GitHub 會給一筆 TXT 紀錄：
   - 名稱：`_github-pages-challenge-<帳號>`
   - 值：一串驗證碼
3. 回到 Cloudflare 的 **DNS → 記錄**，按「**＋新增記錄**」：
   - 類型：`TXT`
   - 名稱：`_github-pages-challenge-<帳號>`（只填這段，Cloudflare 會自動接上 `.example.com`）
   - 內容：GitHub 給的驗證碼
   - TTL：自動

   ![新增 TXT 紀錄後的 DNS 紀錄](/img/posts/cf-txt-record.png)

4. 等紀錄生效（Cloudflare 通常幾分鐘內），回 GitHub 按 **Verify**。

   成功後會顯示 **Successfully verified**，網域旁邊出現綠色的 **Verified**。

   ![GitHub 帳號的 Verified domains](/img/posts/gh-verified-domain.png)

{{% callout "warning" %}}
- 按 **Verify** 前，可以先確認外面查得到這筆紀錄（有印出驗證碼就代表生效了）：

  ```bash
  dig +short TXT _github-pages-challenge-<帳號>.example.com
  ```

- 驗證成功後，這筆 TXT 紀錄要**留著**，不要刪掉：GitHub 之後還會定期檢查。
{{% /callout %}}

# 五、開啟 HTTPS 並重新部署

1. DNS 檢查通過後，GitHub 會自動申請 Let's Encrypt 憑證（可能要等幾分鐘到一小時）。重新整理 Pages 設定頁，**Enforce HTTPS** 可以勾了就勾起來，之後 `http://` 會自動轉到 `https://`。
2. 到 **Actions** 頁面，對部署的 workflow 按 **Run workflow** 重新部署一次。

第二步是 Hugo 要注意的地方：workflow 在 build 時用 `actions/configure-pages` 取得網址當作 `baseURL`：

```yaml
- name: Setup Pages
  id: pages
  uses: actions/configure-pages@v5

- name: Build with Hugo
  run: |
    hugo \
      --minify \
      --baseURL "${{ steps.pages.outputs.base_url }}/"
```

設定 Custom domain 之後，`base_url` 會自動變成 `https://example.com`，所以 **repo 裡完全不用改 `baseURL`**，只要重新跑一次 workflow，網站裡的連結就會換成新網域。舊網址 `<帳號>.github.io` 也會自動轉到新網域。

# 參考資料

- [Managing a custom domain for your GitHub Pages site](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Verifying your custom domain for GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- [Troubleshooting custom domains and GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages)
