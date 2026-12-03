# DEPLOY.md — Build, ký & phát hành JavHDz TV

Tài liệu này hướng dẫn: build local, ký APK, tạo release, setup CI/Secrets và GitHub Pages.

---

## 0. Kiến trúc phát hành

| Repo | Vai trò | Hiển thị |
|---|---|---|
| `haokiet97/javhdz-tv` | **Source** (code + CI workflows) | 🔒 Private |
| `haokiet97/javhdz-tv-release` | **Release**: GitHub Releases (APK) + GitHub Pages (trang tải) | 🌐 Public |

Luồng: push tag `v*` ở repo source → Actions build APK ký bằng secrets → upload asset `app-release.apk` lên **repo release** → trang Pages (trỏ tới `/releases/latest/download/app-release.apk`) tự có bản mới.

---

## 1. Build local

Yêu cầu: JDK 17 + Android SDK (`ANDROID_HOME`).

```bash
export JAVA_HOME=/path/to/jdk17
export PATH=$JAVA_HOME/bin:$PATH
export ANDROID_HOME=/path/to/android-sdk

./gradlew :app:assembleDebug      # APK debug (ký bằng key release nếu có keystore.properties)
./gradlew :app:assembleRelease    # APK release (R8) — ký nếu có keystore
./gradlew :app:testDebugUnitTest  # unit test
./gradlew :app:lintDebug          # lint
```

APK ra ở `app/build/outputs/apk/release/app-release.apk`.

---

## 2. Ký release

### 2.1 Tạo keystore (một lần)

```bash
keytool -genkeypair -v \
  -keystore tools/release-keystore.jks \
  -alias javhdz -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass '<STORE_PASS>' -keypass '<KEY_PASS>' \
  -dname "CN=JavHDz TV, OU=Dev, O=JavHDz, L=HCM, ST=HCM, C=VN"
```

### 2.2 Cấu hình local — `tools/keystore.properties`

File này **KHÔNG commit** (đã nằm trong `.gitignore`). Nội dung:

```properties
storeFile=release-keystore.jks
storePassword=<STORE_PASS>
keyAlias=javhdz
keyPassword=<KEY_PASS>
```

`app/build.gradle.kts` tự đọc theo thứ tự:
1. Service env `KEYSTORE_FILE` + `KEYSTORE_PASSWORD` + `KEY_ALIAS` + `KEY_PASSWORD` (dùng trong CI).
2. File chỉ định bởi `KEYSTORE_PROPERTIES_FILE`.
3. `tools/keystore.properties`, `keystore.properties` (root), `app/keystore.properties`.

> ⚠️ Nếu **không** có keystore → release build ra APK **unsigned** (`app-release-unsigned.apk`), vẫn build được (R8/proguard). CI thường dùng trường hợp này.

> 🔐 **Lưu keystore an toàn** (mất keystore = không thể cập nhật app đè lên bản cũ). Sao lưu `tools/release-keystore.jks` + mật khẩu ngoài máy, hoặc upload lên password manager.

### 2.3 Verify chữ ký

```bash
$ANDROID_HOME/build-tools/34.0.0/apksigner verify --verbose --print-certs \
  app/build/outputs/apk/release/app-release.apk
```

### 2.4 Cài lên TV Box

```bash
adb connect 192.168.100.7:5555
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell monkey -p com.javhdz.tv -c android.intent.category.LEANBACK_LAUNCHER 1
adb logcat -d -b crash     # phải rỗng
```

---

## 3. GitHub Actions — CI

`.github/workflows/android.yml` chạy trên **push/PR vào `main`**:
- JDK 17 (Temurin) + Gradle cache
- `assembleDebug` + `assembleRelease` (unsigned) + `testDebugUnitTest` + `lintDebug`
- Upload artifact: test report, lint report, debug APK

Không cần secret.

---

## 4. GitHub Actions — Release workflow

`.github/workflows/release.yml` chạy khi **push tag `v*`** (hoặc `workflow_dispatch` với input `tag`).

Các bước:
1. Decode keystore từ `KEYSTORE_BASE64` → `$RUNNER_TEMP/keys/release-keystore.jks`.
2. `assembleRelease` với env `KEYSTORE_FILE/KEYSTORE_PASSWORD/KEY_ALIAS/KEY_PASSWORD`.
3. `apksigner verify`.
4. `gh release create/upload` lên **repo public** `haokiet97/javhdz-tv-release`, asset tên cố định **`app-release.apk`**.
5. (best-effort) đính kèm thêm release ở repo source (private).

### 4.1 Setup Secrets (repo source `javhdz-tv`)

| Secret | Giá trị |
|---|---|
| `KEYSTORE_BASE64` | `base64 -w0 tools/release-keystore.jks` |
| `KEYSTORE_PASSWORD` | mật khẩu store |
| `KEY_ALIAS` | `javhdz` |
| `KEY_PASSWORD` | mật khẩu key |
| `RELEASE_REPO_TOKEN` | **PAT** (classic có scope `repo`, hoặc fine-grained với quyền `Contents: Read/Write` trên `javhdz-tv-release`) — dùng để đẩy release sang repo khác |

Tạo nhanh bằng `gh`:

```bash
gh secret set KEYSTORE_BASE64   -R haokiet97/javhdz-tv < <(base64 -w0 tools/release-keystore.jks)
gh secret set KEYSTORE_PASSWORD -R haokiet97/javhdz-tv --body '<STORE_PASS>'
gh secret set KEY_ALIAS         -R haokiet97/javhdz-tv --body 'javhdz'
gh secret set KEY_PASSWORD      -R haokiet97/javhdz-tv --body '<KEY_PASS>'
gh secret set RELEASE_REPO_TOKEN -R haokiet97/javhdz-tv --body '<PAT>'
```

> `KEYSTORE_BASE64`: dùng `base64 -w0` (Linux/WSL, không xuống dòng). Trên macOS: `base64 -i tools/release-keystore.jks | tr -d '\n'`.

### 4.2 Tạo release

```bash
git tag v1.0.0
git push origin v1.0.0
```

Xem kết quả: Actions → Release → Summary (link release + asset). Kiểm tra:
- https://github.com/haokiet97/javhdz-tv-release/releases
- https://github.com/haokiet97/javhdz-tv-release/releases/latest/download/app-release.apk

---

## 5. GitHub Pages

Trang tải nằm ở `docs/` của **repo release**. Cấu hình Pages: `main` branch, thư mục **`/docs`**.

Bật một lần (hoặc bằng UI Settings → Pages):

```bash
gh api -X POST repos/haokiet97/javhdz-tv-release/pages \
  -f "source[branch]=main" -f "source[path]=/docs"
# Nếu đã bật, cập nhật:
gh api -X PUT repos/haokiet97/javhdz-tv-release/pages \
  -f "source[branch]=main" -f "source[path]=/docs"
# Kiểm tra trạng thái/URL
gh api repos/haokiet97/javhdz-tv-release/pages --jq '.html_url, .status'
```

URL dự kiến: **https://haokiet97.github.io/javhdz-tv-release/**

> Nút "Tải APK" trên trang dùng link ổn định
> `https://github.com/haokiet97/javhdz-tv-release/releases/latest/download/app-release.apk`
> nên mỗi lần release mới không cần sửa Pages.

---

## 6. Checklist an ninh

- [x] `*.jks`, `keystore.properties` đã nằm trong `.gitignore`
- [x] Không commit APK (`.gitignore`: `*.apk`)
- [x] `local.properties` không commit
- [x] Keystore chỉ dưới dạng secret/nghĩa đen cục bộ
- [ ] **TODO của người dùng:** sao lưu keystore + mật khẩu ra nơi an toàn
- [ ] **TODO của người dùng:** tạo PAT đặt vào `RELEASE_REPO_TOKEN`, set 4 secret còn lại
