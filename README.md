# Ajwan Dental Clinics, Al Wurud, Riyadh: unofficial website preview

A bilingual preview (English at `/`, Arabic at `/ar/`) for Ajwan Dental Clinics (عيادات أجوان),
12215 King Fahd Road, Al Wurud, Riyadh. Made for the clinic to review. It is not the clinic's
official site and it is not indexed (`noindex, nofollow, nocache` on both routes, plus `robots.txt`).

Built and checked on 17 December 2026.

## Facts and sources

| Fact on the page | Value used | Source |
| --- | --- | --- |
| Trading name | Ajwan Dental Clinics / عيادات أجوان | The clinic's own sign over the entrance (AJWAN CLINICS) and its Google listing, which reads اجوان لطب الاسنان ajwan dental |
| Address | 12215 King Fahd Road, Al Wurud, Riyadh 12215 | Google listing address field, read 17 Dec 2026 |
| Landmark note | The listing's own note names مركز الأندلس التجاري (Al Andalus Commercial Centre) | The listing, read 17 Dec 2026, shown as a note because a visitor will not find the clinic by street number alone |
| WhatsApp | +966 59 296 1020 | **The clinic's own choice**: its listing's website field is the link `https://wa.me/+966592961020`. The page's button opens that number, and the number is printed next to it and in the details block. It is not described anywhere as verified or as a Business account: `wa.me/966592961020` returns a plain number page, and a test showed that page is also what a deliberately fake number returns, so it proves nothing about the account |
| Landline | 011 548 8889 (+966 11 548 8889) | The listing's phone field, read 17 Dec 2026 |
| Hours | Saturday to Thursday 11:00 AM to 9:30 PM, Friday closed | The listing's per-day hours entries, all seven read on 17 Dec 2026 |
| Rating | 4.7 from 227 reviews | Google listing, 17 Dec 2026. The sheet's earlier count was 226; the panel showed 227 |
| Review topics | Clean 26, staff 13, sterilisation 11, medical 9 | The listing's own review-topic chips, read 17 Dec 2026 |
| Photographs | The sign over the entrance, the lounge, the reception desk, two treatment rooms, and the gold name on the interior wall | The clinic's own photographs on its public Google listing, downloaded 17 Dec 2026 |
| Web presence | A wa.me chat link only. No site, no treatment menu, no price list, no roster | The listing, read 17 Dec 2026 |

Google Maps place: https://www.google.com/maps/search/?api=1&query=ajwan+dental+al+wurud+riyadh

### Review quote

Sara ab, two weeks ago, on the clinic's Google listing, quoted as written in Arabic, with our
English rendering labelled as a translation on the English route. Chosen because it is typical:
it names cleanliness and the staff, which are the two biggest topics, and it names no result at
all. The most effusive review on the page was passed over.

### The admission on the page

One plain statement in the body: the only link on the clinic's listing is a WhatsApp chat and there
is no site behind it, no menu, no prices and no roster. Same class as the other previews: what the
listing does not publish.

### Deliberately left out

- **A treatment list.** None is published. The three items on the page are the listing's review
  topics, and the page says so.
- **A doctor roster, prices, insurance, parking.** Not published anywhere verifiable.

## Layout and build

    python3 build.py "/ajwan-clinic" ~/work/build-ajwan

The page opens on what the reviews actually say, which is cleanliness and sterilisation rather than
any procedure, and that is a different lead from the other previews. Hours are a plain seven-day
table with a closed Friday. Palette is measured from the clinic's photographs: walnut panelling,
cream stone, gold lettering. Display type is a serif set roman, unlike the two sans previews.

Photographs in `photos/` are the clinic's own, cropped from the listing. `ba/` holds the shared
before-and-after illustration set; the page says in both languages that those are illustrations and
that they show a change the clinic's own reviews do not describe.

Fonts are self-hosted in `fonts/`.
