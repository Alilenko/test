# Зображення головної сторінки — для завантаження через Designer

Завантажуй **перетягуванням у панель Assets у Designer** (не через API/імпорт) — тоді Webflow
згенерує srcset (`-p-500`, `-p-800`, …). Після цього можна натиснути Compress → WebP.

| Папка | Де на сторінці | Що зробити | srcset зараз |
|---|---|---|---|
| 1-hero-cms | Hero-слайдер (CMS, поле зображення айтема) | завантажити в поле CMS-айтема, замінити | ❌ |
| 2-home-links | Таби/картки `section_home-links` | замінити в Image-елементах | ❌ |
| 3-galerie | Галерея (Winter / Rad / Kneipp) | замінити в Image-елементах | ❌ |
| 4-kontakt | `section_home-contact` (2 картинки) | замінити в Image-елементах | ❌ |
| 5-hintergrund | background-image: карта, panorama (`section_home-brand`), сіре серце | **вже оптимізовано**; srcset для фонів Webflow не робить — замінювати не обов'язково | — |
| 6-logos-icons | Логотипи, партнери, іконки карти, стрілки | дрібні файли, заміна не обов'язкова | — |

Вже мають srcset і НЕ потребують заміни: erlebnisse…webp, unterkuenfte…webp,
region-natur-winter…jpg, herz_bg-image / herz-white_bg-image.

Після заміни — перевір alt-тексти (при заміні зображення в Image-елементі alt зберігається,
але якщо alt береться з Asset — заповни його в Assets).
Старі API-версії (winter, rad, kneipp, map, panorama… з розміром 0 KB в Assets) можна видалити
після заміни.
