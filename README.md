# KAAVYA SILKS â€” 3D Luxury Saree E-Commerce Android App (APK + Source)

Official **Android App (`KaavyaSilks.apk` v1.1.0)** & **Capacitor + React 18** mobile source code for **KAAVYA SILKS** â€” 3D Kanchipuram Silk Showroom, Liquid Glass Mobile Navigation, Live UPI Payments, 6-Digit Email OTP, and Real-Time Super Admin & Delivery Operations.

> Looking for the **Website-only (Vercel-ready)** repository?  
> Visit: **[lokeshloki65/3D-saree-ecommerce-website](https://github.com/lokeshloki65/3D-saree-ecommerce-website)**

---

## Direct Android APK Download (`v1.1.0`)

- **Download Signed APK (`80.38 MB`):** [Download `KaavyaSilks.apk`](https://github.com/lokeshloki65/3D-saree-ecommerce-App/releases/latest)
- **Compatibility:** Android `7.0` (API 24) through Android `16` (API 36)
- **Signature:** Verified APK Signature Scheme v2 (`com.innovationhacks.kaavyasilks`)

### How to Install on Android
1. Tap the download link above to save `KaavyaSilks.apk` on your Android phone.
2. Open the downloaded file (enable *"Install from unknown sources"* if prompted).
3. Launch **Kaavya Silks** â€” edge-to-edge full-screen dark burgundy showroom with zero top bar glitches!

---

## Mobile App Highlights
- **Pure-GPU Luxury Preloader:** Millisecond-0 Royal Burgundy Kaavya Lotus splash with smooth showroom asset warming.
- **Liquid Glass Bottom Navigation Dock:** Tactile fluid tab morphing (`Home Â· Shop Â· Bag Â· Orders Â· Profile`) with safe-area padding for all notches & gesture bars.
- **Native UPI & Razorpay Bridge:** Launches **Google Pay, PhonePe, Paytm, BHIM UPI, Cards, Netbanking & Cash on Delivery** smoothly from inside Android WebView (`MainActivity.java`).
- **Real-Time Firebase Auth & Firestore:** Uses `browserLocalPersistence` + `experimentalForceLongPolling` for fast, zero-hang mobile 4G/5G sync.
- **Cloudinary Mobile Photo Upload:** Automatic client-side image compression + Android 7â€“16 Gallery/Camera permissions for Profile Avatars & Admin Product Photos.
- **Built-in Staff Operations Launcher:** Authorized Admin / Super Admin / Delivery accounts can access **Super Admin, Store Admin, Courier Hub, Delivery Agent & QR Scanner** directly inside `Profile â†’ Account Settings â†’ v14 Â· Staff`.

---

## Build the APK Yourself

```bash
npm install
cp .env.example .env      # Add your Firebase, Razorpay, Cloudinary & EmailJS keys
npm run build
npx cap sync android
cd android
./gradlew assembleDebug   # Or configure your own release keystore for assembleRelease
```

---

## Built By
**Lokesh M (`@loki.uiux`)** â€” Co-Founder & CTO, **[Innovation Hacks](https://innovationhacks.in)**

