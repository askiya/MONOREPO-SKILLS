# Resep animasi Santriverse (Next.js + React)

Versi saat ditulis (2026-11-23): `motion` 14.14, `gsap` 3.15, `@gsap/react`
2.1, `lenis` 1.3, `tw-animate-css` 1.4, Tailwind 4.3. Kunci versi di
`package.json` dan perbarui dengan sengaja.

```bash
pnpm add motion
pnpm add gsap @gsap/react        # hanya bila butuh scroll storytelling
pnpm add lenis                   # hanya untuk landing panjang
pnpm add -D tw-animate-css
```

## 1. Provider: reduced motion + bundle kecil

```tsx
// components/motion-provider.tsx
"use client";
import { LazyMotion, MotionConfig, domAnimation } from "motion/react";

export function MotionProvider({ children }: { children: React.ReactNode }) {
  return (
    <MotionConfig reducedMotion="user" transition={{ duration: 0.25, ease: [0.2, 0.8, 0.2, 1] }}>
      <LazyMotion features={domAnimation} strict>
        {children}
      </LazyMotion>
    </MotionConfig>
  );
}
```

Dengan `strict`, pakai komponen `m` (bukan `motion`):

```tsx
import * as m from "motion/react-m";
```

## 2. Tailwind + tw-animate-css untuk yang sederhana

```tsx
<div className="animate-in fade-in slide-in-from-bottom-2 duration-300 motion-reduce:animate-none">…</div>
<button className="transition active:scale-95 motion-reduce:transition-none">Simpan</button>
```

## 3. Daftar muncul bertahap

```tsx
"use client";
import * as m from "motion/react-m";

const list = { show: { transition: { staggerChildren: 0.04 } } };
const item = { hidden: { opacity: 0, y: 8 }, show: { opacity: 1, y: 0 } };

export function ProductGrid({ products }: { products: { id: string; name: string }[] }) {
  return (
    <m.ul variants={list} initial="hidden" animate="show" className="grid grid-cols-2 gap-3 md:grid-cols-4">
      {products.map((p) => (
        <m.li key={p.id} variants={item} className="rounded-lg border p-3">{p.name}</m.li>
      ))}
    </m.ul>
  );
}
```

## 4. Muncul/hilang dan layout berpindah

```tsx
"use client";
import { AnimatePresence } from "motion/react";
import * as m from "motion/react-m";

export function CartItems({ items, onRemove }: { items: { id: string; name: string }[]; onRemove: (id: string) => void }) {
  return (
    <ul className="divide-y">
      <AnimatePresence initial={false}>
        {items.map((it) => (
          <m.li key={it.id} layout initial={{ opacity: 0, height: 0 }} animate={{ opacity: 1, height: "auto" }} exit={{ opacity: 0, height: 0 }} className="overflow-hidden">
            <div className="flex items-center justify-between py-2">
              {it.name}
              <button onClick={() => onRemove(it.id)} aria-label={`Hapus ${it.name}`}>×</button>
            </div>
          </m.li>
        ))}
      </AnimatePresence>
    </ul>
  );
}
```

Tab aktif yang "meluncur": beri elemen indikator `layoutId="tab-indicator"`.

## 5. Tombol dengan feedback

```tsx
<m.button whileTap={{ scale: 0.96 }} whileHover={{ y: -1 }} transition={{ type: "spring", bounce: 0.4, duration: 0.3 }} className="rounded-xl bg-primary px-4 py-2 text-primary-foreground">
  Bayar
</m.button>
```

## 6. Angka KPI count-up

```tsx
"use client";
import { animate, useInView } from "motion/react";
import { useEffect, useRef } from "react";

export function CountUp({ to }: { to: number }) {
  const ref = useRef<HTMLSpanElement>(null);
  const inView = useInView(ref, { once: true });
  useEffect(() => {
    if (!inView || !ref.current) return;
    const controls = animate(0, to, { duration: 0.6, onUpdate: (v) => { if (ref.current) ref.current.textContent = Math.round(v).toLocaleString("id-ID"); } });
    return () => controls.stop();
  }, [inView, to]);
  return <span ref={ref}>0</span>;
}
```

## 7. Animasi masuk halaman (App Router)

```tsx
// app/(app)/template.tsx: dibuat ulang setiap navigasi
"use client";
import * as m from "motion/react-m";
export default function Template({ children }: { children: React.ReactNode }) {
  return <m.div initial={{ opacity: 0, y: 6 }} animate={{ opacity: 1, y: 0 }}>{children}</m.div>;
}
```

## 8. GSAP untuk landing: teks per baris + reveal saat scroll

```tsx
"use client";
import { useRef } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { SplitText } from "gsap/SplitText";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(useGSAP, ScrollTrigger, SplitText);

export function Hero() {
  const scope = useRef<HTMLDivElement>(null);
  useGSAP(() => {
    const mm = gsap.matchMedia();
    mm.add("(prefers-reduced-motion: no-preference)", () => {
      const split = SplitText.create(".hero-title", { type: "lines", mask: "lines" });
      gsap.from(split.lines, { yPercent: 100, duration: 0.7, ease: "power3.out", stagger: 0.08 });
      gsap.utils.toArray<HTMLElement>("[data-reveal]").forEach((el) =>
        gsap.from(el, { y: 24, opacity: 0, duration: 0.6, scrollTrigger: { trigger: el, start: "top 85%" } }),
      );
    });
  }, { scope });
  return (
    <div ref={scope}>
      <h1 className="hero-title text-5xl font-bold">Belajar membangun aplikasi bersama Santriverse</h1>
      <section data-reveal>…</section>
    </div>
  );
}
```

## 9. Lenis untuk landing panjang

```tsx
// app/(marketing)/layout.tsx
import { ReactLenis } from "lenis/react";
import "lenis/dist/lenis.css";

export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return <ReactLenis root>{children}</ReactLenis>;
}
```

Jangan pakai Lenis di area aplikasi (dashboard, form, dialog).

## 10. Checklist

- [ ] Reduced motion: `MotionConfig reducedMotion="user"` dan `gsap.matchMedia`.
- [ ] Bundle: `LazyMotion` + `m`; GSAP/Lenis hanya di halaman yang memakai.
- [ ] Lighthouse mobile: INP dan CLS tidak memburuk setelah animasi.
- [ ] Tidak ada animasi yang menunda tombol utama bisa diklik.
- [ ] Mode gelap dan HP 375px sudah dicek.
