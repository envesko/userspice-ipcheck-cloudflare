# IPCheck CloudFlare (Deprecated)

On UserSpice 6.2.1, use native `ipCheck()` without this plugin. When active, plugin version 1.0.0 overrides `ipCheck()` and can return Cloudflare's edge IP instead of the visitor's IP.

## Configure native IP detection

Check the effective settings under **Admin > Proxy & CDN**, especially after an upgrade. A readable `usersc/includes/trusted_proxies.php` overrides the database presets and trusted proxy list.

- If your web server already restores the visitor's IP in `REMOTE_ADDR`, leave PHP proxy mode off.
- For direct Cloudflare connections where `REMOTE_ADDR` is the edge IP, enable proxy mode and the **Cloudflare** preset. Fresh installs enable both by default.
- Use **Cloudflare Tunnel** only if all loopback requests come from `cloudflared`. For other proxies, trust only the connecting proxy and the header it sets.

See the [UserSpice 6.2.1 proxy guide](https://github.com/mudmin/UserSpice5/blob/f91786dccb2a8158de30d9203f501d98fd4e7631/users/ai/proxies_and_ips.md.php#L69-L92).

After loading `users/init.php`, use the return value of `ipCheck()` for the visitor's IP and `ClientIP::peer()` for the connection IP.

## Migrate an existing site

On a test copy, check the UserSpice version. If the site runs an older release such as 5.3.1, upgrade the copy to 6.2.1 before configuring **Admin > Proxy & CDN** or deactivating IPCheck CloudFlare.

1. Verify the settings above. Remove direct plugin includes and replace calls to `IPCheck_*` helpers, which disappear after deactivation.
2. Call `ipCheck()` without arguments. Native `ipCheck(true)` leaves `REMOTE_ADDR` unchanged. The named `replace_ip` argument raises an error.
3. Choose **Plugin Manager > Deactivate** for IPCheck CloudFlare. On the next request, confirm `ipCheck()` returns the visitor's IP and the logs record it. Test your IP-based rules.
