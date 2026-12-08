# pur — Pianist Kullanıcı Deposu

**Pianist** işletim sisteminin paket yardımcısı **pie** için uygulama tarifleri. Debian deposunda bulunmayan uygulamalar burada tutulur, Arch'taki AUR'a benzer.

## Kullanım

```bash
pie -Sy          # tarifleri güncelle
pie -Ss not      # ara
pie -S obsidian  # kur
pie -G obsidian  # tarifi göster
```

pie her `pie` ya da `pie -Sy` komutunda bu deponun `main` dalını indirir. Yeni bir tarif eklendiğinde kullanıcılara bir sonraki güncellemede ulaşır.

## Tarifler

| Tarif | Tür | Mimari | Açıklama |
|---|---|---|---|
| `vscodium` | deb | amd64, arm64 | VS Code'un telemetrisiz, açık kaynak derlemesi |
| `obsidian` | deb | amd64 | Markdown tabanlı not alma uygulaması |
| `localsend` | AppImage | amd64 | Yerel ağda dosya gönderme |

## Tarif yazmak

Her tarif deponun ana dizininde `<paket>.pie` adlı bir dosyadır. Şablon için [`ornek.pie.txt`](ornek.pie.txt) dosyasına bakın.

```bash
pkgname=paketadi
pkgdesc="Kısa açıklama"
pkgtype=deb                # deb ya da appimage
arch="amd64 arm64"
pkgurl() { gh_latest sahip/depo "paket_.*_${ARCH}\.deb$"; }
```

## Güvenlik

Tarifler kullanıcının bilgisayarında yönetici yetkisiyle çalışır. Bu yüzden:

- pie her tarifi kurmadan önce ekranda gösterir ve onay ister.
- Gelen her pull request birleştirilmeden önce satır satır incelenir.
- Tarifler yalnızca uygulamanın resmi kaynağından (resmi GitHub sürümleri ya da resmi site) indirme yapmalıdır.
