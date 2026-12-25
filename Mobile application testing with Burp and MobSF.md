# Android / Flutter Dynamic Analysis & Burp Suite Setup Runbook

A clean, end-to-end workflow for connecting an Android emulator (`127.0.0.1:6562`) to **MobSF (Docker)** for Frida SSL-pinning bypass and routing decrypted API traffic into **Burp Suite** via **Super Proxy**.

---

## 1. Prerequisites & Network Setup

1. **Get your host machine's current LAN IP:**
   ```bash
   hostname -I
   ```
   *(Note the primary IP, e.g., `192.168.101.11` — referred to below as `<HOST_IP>`.)*

2. **Verify ADB connection to the emulator on the host:**
   ```bash
   adb devices
   # Expected: 127.0.0.1:6562    device
   ```

3. **Bind `0.0.0.0:6562` on the host** *(avoids MobSF's `127.0.0.1` -> `host.docker.internal` rewrite issue)*:
   ```bash
   adb connect 0.0.0.0:6562
   ```
   *(If your emulator only listens on `127.0.0.1:6562` and refuses `0.0.0.0:6562`, forward it with `socat`:)*
   ```bash
   pkill -f socat
   socat TCP-LISTEN:6562,bind=<HOST_IP>,reuseaddr,fork TCP:127.0.0.1:6562 &
   ```

---

## 2. Launch MobSF (Docker)

Run MobSF with `--network="host"` and pass `0.0.0.0:6562` (or `<HOST_IP>:6562` if using `socat`) as the analyzer identifier:

```bash
docker run -it --rm \
  --network="host" \
  -e MOBSF_ANALYZER_IDENTIFIER=0.0.0.0:6562 \
  opensecurity/mobile-security-framework-mobsf:latest
```

* Open **http://127.0.0.1:8000** in your browser.
* Upload the APK -> click **Dynamic Analysis** -> click **MobSFy Android Runtime** (approve any USB debugging prompt on the emulator if shown).

---

## 3. Inject Frida SSL Bypass via MobSF

1. In MobSF's **Dynamic Analysis** screen, select the auxiliary Frida script(s) for your target app:
   * **Flutter apps:** `ssl-bypass-flutter` *(essential — patches `ssl_verify_peer_cert` in `libflutter.so`)*
   * **Native Java/Kotlin / React Native apps:** `ssl-pinning-bypass`
   * **Optional high-signal hooks:** `crypto-dump-keystore`, `audit-webview`, `bypass-emulator-detection`
2. Click the blue **Load** button to populate the Frida editor.
3. Click the green **Spawn & Inject** button to launch the app with hooks active.
   * *Keep the MobSF container and browser tab open so Frida remains attached to the app process.*

---

## 4. Configure Burp Suite & Emulator Proxy

### A. Burp Suite (Host PC)
1. Go to **Proxy -> Proxy settings** -> select the listener on port `8080` -> click **Edit**.
2. Set **Bind to address** to **`<HOST_IP>`** (or **All interfaces**) on port **`8080`** -> click **OK**.
3. Go to **Proxy -> Intercept** and set **Intercept is off**.

### B. Emulator Proxy Routing
* **For Flutter Apps (ignores Android Wi-Fi proxy) — Use Super Proxy:**
  1. Open **Super Proxy** inside the emulator -> **Add Proxy**.
  2. Set **Protocol:** `HTTP`, **Server:** `<HOST_IP>`, **Port:** `8080`, **Auth:** `None`.
  3. Tap **Save** -> tap **Start** (accept the VPN prompt).
* **For Standard Native / React Native Apps — Use Android Wi-Fi Proxy:**
  ```bash
  adb -s 127.0.0.1:6562 shell settings put global http_proxy <HOST_IP>:8080
  ```

  ### C. Route Emulator Traffic via `iptables` *(Run AFTER MobSFy)*
> **Note:** Run after MobSFy to override its default rules.

1. **Clear existing NAT and global proxy:**
   ```bash
   adb -s 127.0.0.1:6562 shell "su -c 'iptables -t nat -F'"
   adb -s 127.0.0.1:6562 shell settings put global http_proxy :0
   ```
2. **Redirect HTTP/HTTPS to Burp Suite:**
   ```bash
   adb -s 127.0.0.1:6562 shell "su -c 'iptables -t nat -A OUTPUT -p tcp --dport 80 -j DNAT --to-destination <HOST_IP>:8080'"
   adb -s 127.0.0.1:6562 shell "su -c 'iptables -t nat -A OUTPUT -p tcp --dport 443 -j DNAT --to-destination <HOST_IP>:8080'"
   ```
3. **Verify rules:**
   ```bash
   adb -s 127.0.0.1:6562 shell "su -c 'iptables -t nat -L OUTPUT -n -v'"
   ```

---

## 5. Capture, Test & Cleanup

1. **Test Traffic:** Interact with the app on the emulator (login, pull-to-refresh, view profile/policies) and inspect requests under **Burp -> Proxy -> HTTP history** (`Ctrl+R` to send endpoints to **Repeater**).
   * *Note: If the app restarts or crashes, click **Spawn & Inject** in MobSF again to re-patch SSL pinning.*
2. **Generate MobSF Report:** Before closing MobSF, click **Generate Report** in the MobSF UI to save local storage dumps, `logcat` leaks, and static/dynamic findings.
3. **Reset Emulator Network After Testing:**
   * Stop **Super Proxy** in the emulator.
   * Clear any global proxy or `iptables` rules:
     ```bash
     adb -s 127.0.0.1:6562 shell settings put global http_proxy :0
     adb -s 127.0.0.1:6562 shell "iptables -t nat -F"
     ```
