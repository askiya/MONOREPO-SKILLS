# Sistem UI Santriverse (Next.js + Tailwind v4 + shadcn/ui)

## 1. Token di `globals.css`

shadcn menulis variabel warna; sesuaikan nilainya dengan `DESIGN.md`.

```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

:root {
  --background: oklch(0.99 0 0);
  --foreground: oklch(0.15 0.01 260);
  --primary: oklch(0.55 0.2 280);          /* aksen gaya terpilih */
  --primary-foreground: oklch(0.99 0 0);
  --muted: oklch(0.96 0.005 260);
  --muted-foreground: oklch(0.5 0.02 260);
  --border: oklch(0.92 0.005 260);
  --radius: 0.75rem;
}

.dark {
  --background: oklch(0.15 0.01 260);
  --foreground: oklch(0.97 0 0);
  --primary: oklch(0.7 0.17 280);
  --muted: oklch(0.22 0.01 260);
  --muted-foreground: oklch(0.7 0.02 260);
  --border: oklch(0.28 0.01 260);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-border: var(--border);
  --radius-lg: var(--radius);
  --font-sans: var(--font-jakarta);
  --ease-out-soft: cubic-bezier(0.2, 0.8, 0.2, 1);
}
```

## 2. Font dan mode gelap

```tsx
// app/layout.tsx
import { Plus_Jakarta_Sans } from "next/font/google";
import { ThemeProvider } from "next-themes";
import "./globals.css";

const jakarta = Plus_Jakarta_Sans({ subsets: ["latin"], variable: "--font-jakarta" });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="id" suppressHydrationWarning>
      <body className={`${jakarta.variable} bg-background font-sans text-foreground antialiased`}>
        <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

## 3. Empat state data (App Router)

```tsx
// app/(app)/santri/loading.tsx
import { Skeleton } from "@/components/ui/skeleton";
export default function Loading() {
  return <div className="grid gap-3">{Array.from({ length: 6 }, (_, i) => <Skeleton key={i} className="h-14 rounded-lg" />)}</div>;
}

// app/(app)/santri/error.tsx
"use client";
import { Button } from "@/components/ui/button";
export default function Error({ reset }: { error: Error; reset: () => void }) {
  return (
    <div className="grid place-items-center gap-3 py-16 text-center">
      <p className="text-muted-foreground">Data santri belum bisa dimuat.</p>
      <Button onClick={reset}>Coba lagi</Button>
    </div>
  );
}
```

Kosong: tampilkan ikon, satu kalimat, dan tombol aksi ("+ Tambah santri").
Sukses: toast singkat (komponen `sonner` dari shadcn).

## 4. Pola halaman

| Pola | Komponen shadcn |
|---|---|
| Shell admin | `sidebar`, `breadcrumb`, `dropdown-menu`, `avatar` |
| Daftar data | `table` / data table, `input` pencarian, `badge`, `pagination` |
| Detail/ubah | `sheet` (panel samping), `form` + zod, `dialog` konfirmasi |
| Dashboard | `card` KPI, `chart`, `tabs` |
| Mobile | `drawer` (sheet bawah), bottom nav buatan sendiri, tombol besar |
| Login | blok login dari shadcn Blocks |

## 5. Checklist

- [ ] Semua warna lewat token; mode gelap tidak ada teks yang hilang.
- [ ] 375px tanpa scroll horizontal; target sentuh ≥ 44px.
- [ ] Fokus keyboard terlihat; dialog mengembalikan fokus.
- [ ] Setiap halaman data punya loading, kosong, error, sukses.
- [ ] Gambar pakai `next/image` dengan ukuran jelas.
