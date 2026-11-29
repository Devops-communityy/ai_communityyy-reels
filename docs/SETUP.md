# Setup — direct publishing to Instagram, Facebook and Threads

One-time setup, about 30–45 minutes. You need admin access to the @ai_communityyy
Instagram account, the Facebook Page it is linked to, and the Threads profile.

## 0. Prerequisites

- Instagram account is a **Business or Creator** account and is **linked to the Facebook Page**
  (Instagram → Settings → Accounts Center, or Page settings → Linked accounts).
- The Page lives in a **Meta Business portfolio** (business.facebook.com).

## 1. Meta app (Instagram + Facebook)

1. developers.facebook.com → **My Apps → Create app** → use case for managing
   Pages / Instagram content, type **Business**, attach it to your Business portfolio.
2. Add **Instagram API with Facebook Login** and **Facebook Login for Business**.
3. Leaving the app in **Development mode** is fine. You're posting only to accounts
   you admin, so no App Review is needed.

## 2. Non-expiring token (System User)

1. business.facebook.com → **Settings → Users → System users → Add** → role **Admin**.
2. **Assign assets** to the system user: the Facebook Page (full control) and the
   Instagram account (full control).
3. **Settings → Accounts → Apps**: make sure your app is listed.
4. Back on the system user → **Generate token** → pick the app → expiry **Never** →
   permissions:
   `pages_show_list, pages_read_engagement, pages_manage_posts, instagram_basic, instagram_content_publish, business_management`
5. Copy the token. This becomes `META_ACCESS_TOKEN`. (The publisher derives the Page
   token from it automatically; that one doesn't expire either.)

## 3. Find the IDs

Use the Graph API Explorer (developers.facebook.com/tools/explorer) with the token above:

```
GET /me/accounts?fields=id,name                       → FB_PAGE_ID
GET /<FB_PAGE_ID>?fields=instagram_business_account   → IG_USER_ID (the "id" inside)
```

## 4. Threads

Threads uses its own API host and token, so treat it as a separate app.

1. developers.facebook.com → **Create app** → use case **Access the Threads API**.
2. Permissions: add `threads_basic` and `threads_content_publish`.
3. **App roles → Roles → Add people → Threads Tester** → enter the Threads username.
   Then in the Threads app: **Settings → Account → Website permissions → Invites → Accept**.
4. In the app's Threads use case, use the **User Token Generator** to get a short-lived token,
   then exchange it for a 60-day one:

   ```bash
   curl "https://graph.threads.net/access_token?grant_type=th_exchange_token&client_secret=<THREADS_APP_SECRET>&access_token=<SHORT_TOKEN>"
   curl "https://graph.threads.net/v1.0/me?fields=id,username&access_token=<LONG_TOKEN>"   # → THREADS_USER_ID
   ```

The weekly `Token refresh & health` workflow keeps this token alive. You never
have to redo step 4 unless the workflow goes red for more than ~60 days.

## 5. PAT so the workflow can rotate the Threads token

github.com → Settings → Developer settings → **Fine-grained tokens** → repository
access: *only* `ai_communityyy-reels` → permission **Secrets: Read and write**.
Save it as `GH_SECRETS_PAT`.

## 6. Add secrets to the repo

Repo → Settings → Secrets and variables → Actions, or with the gh CLI:

```bash
R=Devops-communityy/ai_communityyy-reels
gh secret set META_ACCESS_TOKEN    -R $R
gh secret set FB_PAGE_ID           -R $R
gh secret set IG_USER_ID           -R $R
gh secret set THREADS_ACCESS_TOKEN -R $R
gh secret set THREADS_USER_ID      -R $R
gh secret set GH_SECRETS_PAT       -R $R
```

Optional **variables** (not secrets):

| Variable | Default | When to set |
|---|---|---|
| `GRAPH_API_VERSION` | `v26.0` | When Meta retires the version (they email you) |
| `POST_TIMEZONE` | `Asia/Kolkata` | Timezone for `publish_at` values without an offset |
| `MEDIA_BASE_URL` | raw.githubusercontent.com at the run's commit | If Threads/IG fail with `FAILED_DOWNLOADING_*`: enable GitHub Pages and set `https://devops-communityy.github.io/ai_communityyy-reels/` |

## 7. First test

1. **Actions → Token refresh & health → Run workflow**. All checks should be green.
2. Add a test post with `platforms: [threads]`, merge, then **Actions → Publish social posts →
   Run workflow** with `only = reels/<name>`.
3. Once that works, drop the `platforms` line so posts go to all three.

## Limits to know

- Instagram: 100 API posts per 24h (carousel = 1). JPEG only for images, up to 10 slides.
- Facebook Reels: 30 per 24h; 9:16, 3–90 seconds.
- Threads: 250 posts per 24h; text max 500 chars (use the `threads.text` override).
- Repo is public, so anything committed here is public before it's posted. Don't
  commit something you want to keep secret until launch day.
