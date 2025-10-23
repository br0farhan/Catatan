## Error Yang terjadi di XCODE | IOS Build Error
- no such module flutter
- import package


### Penyebab Umum
1. Cache module Xcode rusak.
2. Cocoapods belum singkron.
3. Import module tidak ter-link dengan benar.
4. Flutter.framework tidak ditemukan karena folder **ios/folder** hilang.

## LANGKAH 1 
- flutter clean
- rm -rf ios/Pods
- rm -rf ios/Podfile.lock
- rm -rf ios/.symlinks
- rm -rf ios/Flutter/Flutter.framework
- rm -rf ios/Flutter/Flutter.podspec
- flutter pub get

## LANGKAH 2 | Update Cocoapods 
- cd ios
- pod repo update
- pod install --repo-update

Jika kamu memakai `Mac M1/M2/M3 (Apple Silicon)`, jalankan dengan Rosetta (biar aman):
- arch -x86_64 pod install --repo-update

## LANGKAH 3
`Pastikan use_frameworks!` diaktifkan!
Buka file **ios/Podfile**
```
use_frameworks!
use_modular_headers!
```
Jika sudah ada, Jangan ubah urutan depedency lain, hanya pastikan kedua baris ini aktif.

## LANGKAH 4 | Rebuild IOS
```
flutter build ios --no-codesign
```

## Langkah 5: Buka kembali di Xcode
Buka file .xcworkspace (jangan .xcodeproj) di Xcode:
`open ios/Runner.xcworkspace`

Pilih target Runner.

```Menu: Product > Clean Build Folder (tahan Option ⌥ saat klik "Product").```

Setelah itu Archive lagi via:
- Product > Archive
