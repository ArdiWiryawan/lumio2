# Panduan Gambar

## Cover Buku

Saat ini aplikasi menggunakan gambar dari Unsplash API untuk cover buku. Setiap buku memiliki URL gambar yang tersimpan di `src/lib/data.ts`.

### Format URL Unsplash

```
https://images.unsplash.com/photo-{id}?w={width}&h={height}&fit=crop
```

Parameter:
- `w`: Width gambar (misalnya: 400px)
- `h`: Height gambar (misalnya: 600px untuk rasio 2:3)
- `fit=crop`: Crop gambar agar sesuai dimensi

### Konfigurasi Next.js

Domain Unsplash sudah dikonfigurasi di `next.config.ts`:

```typescript
images: {
  remotePatterns: [
    {
      protocol: 'https',
      hostname: 'images.unsplash.com',
      pathname: '/**',
    },
  ],
}
```

### Mengganti Gambar

Untuk mengganti gambar cover buku:

1. Buka `src/lib/data.ts`
2. Cari buku yang ingin diubah
3. Update field `coverImage` dengan URL gambar baru dari Unsplash atau sumber lain

### Menambahkan Domain Gambar Baru

Jika ingin menggunakan sumber gambar lain (misalnya: imgur, cloudinary), tambahkan domain di `next.config.ts`:

```typescript
images: {
  remotePatterns: [
    {
      protocol: 'https',
      hostname: 'images.unsplash.com',
      pathname: '/**',
    },
    {
      protocol: 'https',
      hostname: 'your-domain.com',
      pathname: '/**',
    },
  ],
}
```

### Komponen yang Menggunakan Gambar

- `BookSummaryCard.tsx`: Card buku di grid
- `page.tsx` (hero section): Showcase buku di hero
- `page.tsx` (trending): Daftar buku trending
- `page.tsx` (new releases): Daftar buku baru

## Catatan

- Gambar dari Unsplash gratis untuk penggunaan non-komersial
- Untuk produksi, disarankan menggunakan CDN sendiri atau layanan image hosting
- Gunakan Next.js Image component untuk optimasi otomatis
