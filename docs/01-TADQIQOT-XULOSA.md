# Tadqiqot xulosasi

> **Sana:** 2026-10-11. Tadqiqot 7 yo'nalishda olib borildi va jami 372 ta manba ko'rib chiqildi. Har bir yo'nalishning xom natijalari (inglizcha) `research/01…07` fayllarida.
> **Ishonchlilik:** tadqiqot agentlari faktlarning bir qismini o'zlari `gh`, `npm view` va WebFetch orqali tekshirgan. Alohida mustaqil tekshiruv bosqichi esa limit tugagani sababli o'tkazilmadi. Muhim qaror qabul qilishdan oldin tegishli manbani qayta ochib ko'rish kerak. Narxlar saytlarning o'zidan olingan (2026-10-11 holatiga).

## 1. Eng muhim xulosalar

1. **GitHub'da tayyor generator yo'q.** Ko'p foydalanuvchili, vizual konstruktorli open-source taklifnoma generatori topilmadi. Fork qilishga arzigulik loyiha yo'q. Boshqa loyihalardan faqat g'oya olamiz, kod olmaymiz.
2. **O'zbekiston bozorida bo'sh joy bor.** 10+ servis ishlaydi, lekin deyarli hammasi "shablon + forma" yoki Telegram orqali buyurtma qabul qiladi. Haqiqiy self-serve konstruktor va mehmonlarni kuzatadigan dashboard hech kimda yo'q.
3. **Narxlar past va bepul variantlar ham bor.** Oddiy self-serve 9 000–50 000 so'm, to'liq paket 149 000–349 000 so'm, VIP 599 000+ so'm. Shaxsiy link qo'shimcha xizmat sifatida ~167 000 so'mga sotiladi (Withlove). Bepul raqobatchilar ham bor (taklifiy.uz). Demak, narx bilan emas, **sifat va qulaylik** bilan yutish kerak.
4. **Mintaqaviy biznes modeli.** Mintaqada bir martalik to'lov va linkning amal qilish muddati (72 soat bepul … 6–12 oy) norma hisoblanadi. G'arbdagi bepul modellar (Joy, Zola) pulni registr va reklamadan topadi, bizga mos emas.
5. **Asosiy arxitektura saboqi:** ma'lumot (faktlar) va dizayn alohida saqlanishi kerak. Shunda shablon almashtirilganda kontent yo'qolmaydi (Minted, Chung Doi, WedSites shunday qiladi).
6. **Bloklarga asoslangan editor ishonchli ishlaydi.** Erkin canvas esa telefonda buziladi, buni Canva'ning o'zi ham tan oladi. To'g'ri yo'l — gibrid: bloklar va cheklangan erkinlik, keyinroq "poster" rejimi.
7. **Vue uchun tayyor page-builder yo'q.** Faol rivojlanayotgan va ichiga joylasa bo'ladigan Vue builder topilmadi (Puck va Craft.js faqat React uchun). Shu sababli o'z schema-driven editorimizni Shopify/Puck uslubida yozamiz.
8. **Link preview uchun server render shart.** Telegram va WhatsApp preview'i ishlashi uchun HTML va OG teglar serverda tayyorlanishi kerak. Faqat SPA bo'lsa, preview chiqmaydi.
9. **Musiqa faqat mehmon bosgandan keyin chaladi** (brauzerlarning autoplay siyosati). Yechim — "Taklifnomani ochish" tugmali cover. iOS'da `play()` aynan click handler ichida chaqirilishi kerak.
10. **Ko'p mashhur to'y shriftlarida o'zbek harflari yo'q** (қ ғ ҳ yoki ʻ). Shriftlar ro'yxatini qo'lda tanlaymiz va har birini tekshiramiz.
11. **Mehmonlar qanday ochadi:** asosan Telegram, Instagram yoki WhatsApp'ning ichki brauzerida. Telefonlarning 83% i Android (StatCounter, 2026-avgust). Telegram'ni o'zbeklarning 70% i afzal ko'radi (CAB, 2023). Sahifa yengil bo'lishi va shu brauzerlarda test qilinishi shart.
12. **Ko'p tadbirli to'ylar raqobatchilarda qo'llab-quvvatlanmaydi.** Nahor oshi, qiz oshi, nikoh va kechki to'y uchun alohida dastur va har bir tadbirga alohida RSVP bizning differensiatorimiz bo'ladi.
13. **Shaxsiy (har bir mehmonga alohida) linklar** — eng ko'p pul to'lanadigan funksiya. `?to=Ism` faqat kosmetik vazifa bajaradi. Kim ochganini va kim javob berganini kuzatish uchun tasodifiy token kerak.
14. **Versiyalar.** .NET 8 va 9 ning supporti **2026-11-10** da tugaydi, shuning uchun .NET 10 LTS bilan boshlaymiz. Joriy barqaror versiyalar: Nuxt 4.6, Vue 3.5, Vite 8, Tailwind 4, PostgreSQL 18, Node 24 LTS.
15. **Litsenziya tuzoqlari.** AutoMapper 15+, MediatR 13+, PrimeVue 5, GSAP, ImageSharp va MinIO (arxivlangan) — public bo'ladigan repo uchun mos emas.
16. **Musiqaning mualliflik huquqi — eng katta yuridik xavf.** Raqobatchilar tijoriy qo'shiqlarni litsenziyasiz ishlatmoqda, O'zbekistonda esa to'ylarda mualliflik huquqi nazorati kuchaygan.
17. **Shaxsiy ma'lumotlar.** 2026-03-27 dan kuchga kirgan qonun (No. 1125) majburiy lokalizatsiyani biometrik va genetik ma'lumotlarga toraytirgan. Mehmonlarning ism va telefon raqamlarini chet eldagi serverda saqlash ehtimol ruxsat etilgan, lekin buni advokat bilan tasdiqlash kerak.

## 2. Raqobatchilar

### 2.1 O'zbekiston va MDH

| Servis | Model | Narx | Diqqatga sazovor |
|---|---|---|---|
| taklifnomachi.uz | Telegram orqali buyurtma, 50% oldindan | 199k / 349k / VIP 599k+ so'm | Link to'ydan keyin 6 oy ishlaydi, VIP'da shaxsiy subdomen. Self-serve yo'q |
| e-taklif.uz | Forma to'ldiriladi, sahifa yaratiladi | 95k so'mdan | ~500 shablon, marosimlar bo'yicha kategoriyalar. ID'lar raqamli (`/s/13080`), ya'ni boshqalarning taklifnomasini topish oson. Musiqa litsenziyasiz |
| taklifnoma.net | Shablon editor | 149k–299k so'm | Jonli RSVP dashboard, Excel eksport, dress-code |
| e-invitation.uz | Publish uchun to'lanadi | 150k so'm | 8 til (kirill ham bor), shaxsiy linklar, share rasmini tanlash, RSVP Telegram botga keladi |
| taklifiy.uz | Bepul + coin (Payme) | Bepul | Dizaynerlar marketplace'i, 4 til |
| mytaklif.uz | Forma + jonli preview | 50k so'm, bir martalik | Tilaklar doskasi, to'yona karta. To'lov qo'lda tasdiqlanadi |
| e-taklifnomachi.uz | 72 soat bepul | 9k so'm/2 oy, Premium 40k so'm/2 oy | Click orqali avtomatik aktivatsiya |
| invia.uz | Classic / Premium | 150k / 200k so'm; RSVP +30k; shaxsiy link 3k/dona | Link 2 oy ishlaydi |
| invitely.uz | 3 oylik sayt | 400k so'm | — |
| Withlove | — | Vanity link 167k so'm, mehmon linki 21k so'm | `withlove.uz/ism` ko'rinishidagi link |
| toi.com.kz (KZ) | Yasash bepul + premium | Agentlik uchun 10 000 tenge/oy | Cheksiz taklifnoma |
| online-shaqyru.kz (KZ) | Menejer orqali | 9 900–17 900 tenge | RSVP Google Sheet'ga yoziladi. Tahrir faqat ish vaqtida |

### 2.2 Global

| Mahsulot | Model | Biz uchun saboq |
|---|---|---|
| Joy, Zola, The Knot, Minted | Bepul (registr, print, reklama hisobidan) | Joy'da vanity link bepul, custom domen ~$15–20/yil. Minted'da shablon almashtirilganda kontent saqlanadi |
| Greenvelope | Yuborilgan taklifnoma uchun to'lov ($19/20 mehmon … $199/200 mehmon) | Animatsiyali konvert. Har bir mehmon bo'yicha "ochdi / javob berdi" statusi. Eslatmalar |
| Paperless Post | $0.50–1.44 har mehmonga | 9 soniyalik konvert intro'si xato bo'lib chiqdi → cover qisqa bo'lishi kerak |
| Riley & Grey | Yasash bepul, publish pullik | "Pay-to-publish" modeli |
| Our Wedding Link (Indoneziya) | Rp50k–280k | Autosave, versiyalar tarixi, oson va murakkab rejim, nomni 30 kunga qulflash |
| MarryIO (Indoneziya) | ~Rp149–179k | Bo'limlar ro'yxati + jonli preview. RSVP ~10 soniyada to'ldiriladi |
| Mengundang (Indoneziya) | — | "Xabar + shaxsiy link"ni bir bosishda nusxalash (WhatsApp uchun) |
| Chung Doi (Vyetnam) | 3 kun bepul, keyin bir martalik to'lov | Mehmonga mos salomlashuv, 16 til (o'zbek tili ham bor) |
| Davetiyem (Turkiya) | TRY 599–799 | Cloudflare Turnstile, 8 ta royalty-free trek, "kinematik" intro |
| LidFly (Rossiya) | 490 RUB / 30 kun | Saytni chat orqali yasash (AI) |
| Partiful | Bepul | Faoliyat lentasi, sig'im limiti va kutish ro'yxati |

### 2.3 Open-source (GitHub)

Litsenziyalarni agentlar LICENSE faylidan o'qigan. ⭐ — 2026-10-11 holatiga.

| Repo | ⭐ | Litsenziya | Stack | Nima olamiz |
|---|---|---|---|---|
| rampatra/wedding-website | 1 837 | GPL-3.0 | statik | Faqat g'oya |
| dewanakl/undangan | 809 | MIT | vanilla JS | `?to=Ism`, cover, tilaklar devori |
| hallee9000/wedding-invitation-for-programmers | 805 | GPL-3.0 | — | Faqat g'oya |
| heejin-hwang/mobile-wedding-invitation | 440 | MIT | — | Mobil UX |
| sakeenah-wedding/template | 207 | Apache-2.0 | Bun + React + Hono + PG | `/{uid}?guest=` sxemasi, multi-tenant model |
| dannycahyo/weddingly-builder | 23 | MIT | Astro + React + Prisma | Bo'limli builder, cover → musiqa |
| buqiyuan/vite-vue3-lowcode | 3.4k | MIT | Vue 3 + Element Plus | 2024 dan beri yangilanmagan, faqat g'oya |
| vue-wswg-editor | 66 | MIT | Vue 3 | Registry → forma → JSON pattern'i |
| Puck | 13.4k | MIT | React (0.23, 1.0 gacha) | Komponent konfiguratsiyasi va maydonlar modeli |
| GrapesJS | 26.3k | BSD-3 | framework'ga bog'liq emas | Erkin HTML tahrirlaydi, bizga mos emas |
| WeddingShare/Memtly | 912 | GPL-3.0 | C# | QR orqali mehmon rasmlarini yig'ish (g'oya) |
| IslamAsankojoev/invitation | 0 | — | Next.js 15 + Prisma + dnd-kit | G'oyasi bizga eng yaqin loyiha |
| Tuxtamurod-Jurayev/Taklifnoma (mytaklif) | — | Litsenziyasiz | React + Supabase | Faqat g'oya. `.env` commit qilib yuborilgan — saboq sifatida |

**Qoida:** GPL, AGPL va litsenziyasiz repolardan kod ko'chirilmaydi, faqat g'oya olinadi. MIT, Apache yoki BSD kodidan foydalanilsa, `THIRD_PARTY_NOTICES` ga yoziladi.

## 3. Texnik topilmalar

- **Link preview:**
  - WhatsApp talablari: og:title, og:description va og:url head ichida bo'lishi, head HTML'ning birinchi 300 KB ichida tugashi, og:image absolute URL, <600 KB va kamida 300 px eni bilan.
  - Telegram crawler'ining xatti-harakati hujjatlashtirilmagan va preview'ni qattiq keshlaydi. Yangilash @WebpageBot orqali, lekin u ham har doim ishlamaydi.
  - Bitta Telegram bug report'ida preview faqat 1 MB'li PNG o'rniga 84 KB'li JPEG qo'yilgandan keyin chiqqan → OG rasm 1200x630 JPEG, kichik hajmda, URL'da `?v=hash` bilan.
- **Autoplay:**
  - Chrome ovozli ijroga faqat foydalanuvchi harakatidan keyin ruxsat beradi.
  - iOS'da `play()` click/touchend handler ichida **sinxron** chaqirilishi kerak.
  - Web Audio emas, `HTMLAudioElement` ishlatiladi (iOS'da silent switch Web Audio'ni o'chiradi).
  - Ichki brauzerlar (Telegram, Instagram) bo'yicha rasmiy hujjat yo'q, shuning uchun "▶" zaxira tugmasi doim bo'ladi.
- **Konstruktor:**
  - Container queries (`cqw`) ishlatsak, iframe'siz preview qilish mumkin.
  - Pinia + immer, autosave + `If-Match`, IndexedDB bufer.
  - Mobilda tahrir bottom sheet orqali, `contenteditable`'ni telefonda avval sinab ko'rish kerak.
- **Shriftlar** (cmap tahlili):
  - To'liq qamrov: Cormorant Garamond, Montserrat, Lora, EB Garamond, Noto Serif/Sans, Inter.
  - Muammoli: Playfair Display, Jost, Marck Script, Tenor Sans, Amatic SC (`Қ Ғ Ҳ` yo'q). Dancing Script, Cinzel, Parisienne (kirill umuman yo'q).
  - Great Vibes bo'yicha natijalar bir-biriga zid, test qilib aniqlanadi.
- **Xaritalar:**
  - Yandex O'zbekistonda eng ko'p ishlatiladi (oylik ~2.8M foydalanuvchi). Ikkinchi o'rinda 2GIS, keyin Google.
  - Koordinatalar tartibi turlicha: Yandex web — `lon,lat`, Yandex marshrut — `lat,lon`, 2GIS — `lon,lat`.
- **Sana:** brauzerdagi Intl o'zbekcha uchun noto'g'ri yoki to'liq bo'lmagan format beradi. Oy va hafta kunlari jadvallarini o'zimiz yozamiz.
- **Kalendar:** Google linki va `.ics` fayl. `add-to-calendar-button` kutubxonasi Elastic License ostida, ishlatilmaydi.
- **Animatsiya:** CSS + motion-v (MIT). AOS 2024 dan beri yangilanmagan. GSAP litsenziyasi Webflow'ga raqobatchi vositalarni taqiqlaydi. Lenis past darajali telefonlarda sekin ishlaydi.
- **Tarmoq:** O'zbekistonda mobil internet mediani 61 Mbps (Toshkentda ~92), viloyatlarda sekinroq. Contabo Germaniyadan Toshkentgacha ping ~100 ms.
- **Telegram login:** hozir OIDC asosida (oauth.telegram.org, PKCE), eski widget arxivlangan, localhost'da ishlamaydi.
- **SMS:** Eskiz ~95 so'm, faqat yuridik shaxslar uchun, alfa-nom 1–2 oyda tasdiqlanadi. Telegram Gateway ~$0.01.
- **Analitika:** o'zimiz yozamiz. Umami'da har bir taklifnoma egasi uchun alohida ko'rinish yo'q. Plausible CE AGPL litsenziyada va ClickHouse + ~2 GB RAM talab qiladi.
- **Storage:** MinIO 2026-04 da arxivlangan → local disk. Keyin R2, SeaweedFS yoki RustFS (1.0, 2026-09).
- **Slug:** 8 belgi × 31 belgili alfavit ≈ 8.5·10¹¹ kombinatsiya. 1 mln taklifnoma bo'lganda tasodifiy urinish bilan haqiqiy slug'ni topish ehtimoli ~1.2·10⁻⁶.

## 4. Madaniy va huquqiy omillar

- **Marosimlar:** nikoh to'yi, fotiha to'yi (Andijonda "bo'ldi-bo'ldi"), qiz uzatish, qiz oshi, nahor oshi, kelin salom, beshik to'yi, sunnat (xatna) to'yi, muchal, yubiley, tug'ilgan kun. Raqobatchilarda yana aqiqa, iftorlik, bitiruv va korporativ ham bor.
- **Matn tuzilishi:** salom → murojaat → tadbir nomi → sana va vaqt → joy → hurmat formulasi → "X oilasi" yoki "X xonadoni" (kuyov va kelin tomonlari alohida), shuningdek mahalla, ko'cha va **mo'ljal**.
- **Til va alifbo:** lotin asosiy, kirill katta yoshdagilar uchun kerak, rus tili majburiy. Alifbo islohoti: Senat 2026-09-10 da 28 harfli alifboni ma'qullagan (Ş Ç Ö Ğ), kuchga kirish sanasi tasdiqlanmagan.
- **VM qarori 589 (2024-09-16):** mehmonlar soniga cheklov (oilaviy tadbir 200, osh 250, qo'sh to'y 250–300) va ba'zi urf-odatlar taqiqlangan (kuyov navkari, ota ko'rdi, sep yoydi, pul yoki mato tarqatish). Shablonlar bularni targ'ib qilmasligi kerak.
- **Ehson** (xotira marosimi) taklifnomalari bozorda bor. Ularni qo'llab-quvvatlash alohida qaror talab qiladi (ohang va moderatsiya masalasi).
- **Foydalanuvchi kontenti:** sayt egasi noqonuniy kontentni olib tashlashi shart, davlat buyrug'i bo'yicha 24 soat ichida.
- **To'lovlar:** Payme, Click va Uzum ro'yxatdan o'tgan biznes va hisob raqami talab qiladi. YaTT bunga mos keladimi, manbalar bir-biriga zid. 2026 dan YaTT 1% aylanma soliq to'laydi.
- **Rasmlar:** ko'p oilalar kelin rasmining ochiq turishini xohlamaydi → rasmsiz yoki "kamtarona" shablonlar ham kerak (bu xulosa bozordan chiqarilgan, Oybek tasdiqlashi kerak).
- **Yuz tasvirlari:** bitta yuridik firma ularni biometrik ma'lumot deb hisoblaydi. Rasmlarning chet el serverida saqlanishi masalasi advokat bilan tekshiriladi.

## 5. Dependency litsenziyalari

- **Ishlatamiz (permissive):** Nuxt, Vue, Nuxt UI, Reka UI, Tailwind, Zod, Pinia, immer, vue-draggable-plus, Tiptap (core), motion-v, culori, embla-carousel, qrcode, idb-keyval, Mapperly, NetVips, QRCoder, JsonSchema.Net, Telegram.Bot, MailKit, Serilog, Fontsource shriftlari (OFL).
- **Ishlatmaymiz:** AutoMapper ≥15, MediatR ≥13 (RPL-1.5 yoki tijoriy litsenziya), PrimeVue 5 (PrimeUI License), GSAP (no-code builder cheklovi), ImageSharp (Six Labors Split License), MinIO (arxivlangan, AGPL), Easyblocks, Webstudio va Silex (AGPL), Polotno va tldraw (pullik), GrapesJS Studio SDK (tijoriy), add-to-calendar-button (Elastic).

## 6. Xom tadqiqot fayllari

| Fayl | Mavzu | Manbalar |
|---|---|---|
| [research/01-github-oss.md](research/01-github-oss.md) | GitHub'dagi open-source loyihalar | 50 |
| [research/02-commercial-global.md](research/02-commercial-global.md) | Global tijoriy raqobatchilar | 51 |
| [research/03-uz-cis-market.md](research/03-uz-cis-market.md) | O'zbekiston va MDH bozori | 48 |
| [research/04-constructor-tech.md](research/04-constructor-tech.md) | Konstruktor texnologiyasi | 51 |
| [research/05-guest-page-ux.md](research/05-guest-page-ux.md) | Mehmon sahifasi: funksiyalar va UX | 52 |
| [research/06-platform-saas.md](research/06-platform-saas.md) | Platforma: auth, rollar, analitika, slug, media, ops | 65 |
| [research/07-stack-architecture.md](research/07-stack-architecture.md) | Stack va arxitektura variantlari | 55 |
