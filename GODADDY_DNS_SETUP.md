# GoDaddy DNS Setup for GitHub Pages (barcaglobal.com)

## Quick Setup Steps

### 1. Log into GoDaddy
- Go to https://www.godaddy.com
- Click "My Products"
- Find `barcaglobal.com` and click "DNS" or "Manage DNS"

### 2. Delete Existing A Records
- Find any A records with Name: `@` (or blank)
- Delete them (click the trash icon)

### 3. Add 4 A Records
Add these 4 A records (one at a time):

**Record 1:**
- **Type**: A
- **Name**: `@`
- **Value**: `185.199.108.153`
- **TTL**: 1 hour (or default)

**Record 2:**
- **Type**: A
- **Name**: `@`
- **Value**: `185.199.109.153`
- **TTL**: 1 hour (or default)

**Record 3:**
- **Type**: A
- **Name**: `@`
- **Value**: `185.199.110.153`
- **TTL**: 1 hour (or default)

**Record 4:**
- **Type**: A
- **Name**: `@`
- **Value**: `185.199.111.153`
- **TTL**: 1 hour (or default)

### 4. Save Changes
- Click "Save" after adding all 4 records

### 5. Verify on GitHub
1. Go to: https://github.com/marisha-mv/barca/settings/pages
2. Make sure:
   - Source: Branch `main`, Folder `/ (root)`
   - Custom domain: `barcaglobal.com` is entered
3. Wait for DNS to propagate (5-30 minutes usually)

### 6. Check DNS Propagation
Visit: https://www.whatsmydns.net/#A/barcaglobal.com

You should see the 4 GitHub IP addresses once DNS has propagated.

### Troubleshooting

**If the site doesn't load after 30 minutes:**
- Double-check all 4 A records are added correctly
- Make sure the Name field is `@` (not `www` or blank)
- Verify GitHub Pages shows your custom domain with a green checkmark
- Try clearing your browser cache

**If you see "Not Secure" or HTTPS issues:**
- Wait a bit longer for DNS to fully propagate
- In GitHub Pages settings, make sure "Enforce HTTPS" is checked (this option appears after DNS is verified)

