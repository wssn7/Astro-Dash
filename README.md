# Astro Dash — Pacote PWA & Android

## Opção 1: GitHub Pages + PWABuilder (sem instalar Android Studio)
1. Crie um repositório no GitHub e envie todos os arquivos desta pasta (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).
2. Ative o **GitHub Pages** em `Settings > Pages` (branch `main`, pasta `/root`).
3. Abra a URL gerada no **PWABuilder** para gerar o pacote `.aab` da Play Store.
   *Dica:* Para a Play Store, converta `icon.svg` para `icon-512.png` (512x512) e adicione-o no `manifest.json`.

## Opção 2: Capacitor (100% offline, sem servidor)
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Astro Dash" "com.seudominio.astrodash" --web-dir .
npx cap add android
npx cap open android
```
No Android Studio, vá em **Build > Generate Signed Bundle / APK** e escolha **Android App Bundle (.aab)**.
