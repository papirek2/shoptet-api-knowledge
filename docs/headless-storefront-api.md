# Shoptet Headless Storefront API — praktická příručka

**Zdroj:** oficiální dokumentace https://api.docs.shoptet.com/shoptet-headless-api/schema, staženo 2026-12-20.
Úplné schéma včetně průvodce je v [`../headless/schema.graphql`](../headless/schema.graphql) (hlídá ho GitHub Action,
změny hlásí issue). Marketing: https://www.shoptetpremium.cz/headless-storefront-api/

> ⚠️ **Beta.** Schéma se může měnit, Shoptet slibuje informovat předem. Limity a čísla níže číst z odpovědí,
> ne natvrdo v kódu.

---

## K čemu to je a jak se to liší od REST API

| | Private REST API (`api.myshoptet.com`) | Headless Storefront API |
|---|---|---|
| Účel | **administrace** e-shopu: objednávky, sklad, zákazníci, zápisy | **pohled zákazníka**: katalog, obsah, košík → checkout Shoptetu |
| Formát | REST + JSON | **GraphQL** (jeden endpoint, introspekce zapnutá) |
| Endpoint | `https://api.myshoptet.com/api/...` | `POST https://<doména-eshopu>/api/storefront` (každý e-shop na své doméně) |
| Autentizace | `Shoptet-Private-API-Token` | merchant token `shph_…` → výměna za access token (15 min) → `Authorization: Bearer` |
| Ceny | administrátorské (ceníky, nákupní…) | **jak je vidí anonymní zákazník** (akce, kupóny, množstevní slevy v košíku) |
| Objednávky | `POST /api/orders` (vytvořit lze) | **nelze vytvořit**, jen předat košík do checkoutu Shoptetu |
| Limity | 3 souběžná spojení na token | rozpočet „ceny dotazů" (viz níže), oddělený od REST |
| Dostupnost | Premium | Premium, **aktivuje KAM** (Key Account Manager) e-shopu, beta, bez příplatku |

Headless **REST nenahrazuje, doplňuje ho**. Vypnutí Headless nemá dopad na šablonu e-shopu.

Shoptet ho zatím doporučuje spíš na **menší use-casy a widgety** než jako náhradu celého e-shopu.

---

## Autentizace

1. **Merchant token** vytvoří správce e-shopu v administraci: **Propojení → Headless** → přidat token (název
   povinný a unikátní, technický kontaktní e-mail volitelný). Token se ukáže **jen jednou**.
   - Tvar `shph_` + 64 hex znaků. **Nevyprší.** Platí jen pro jeden e-shop.
   - Ukládat jako heslo: **jen na serveru** (secrets), nikdy v prohlížeči, v mobilní appce ani v repu.
   - Zrušení: smazat v administraci. Už vydané access tokeny doběhnou (max 15 min).
2. **Výměna za access token** (bez těla, **koncové lomítko povinné**):
   ```bash
   curl -X POST https://<doména>/action/HeadlessApi/token/ -H "Authorization: Bearer <merchant-token>"
   # → {"access_token":"…","token_type":"Bearer","expires_in":900}
   ```
   Chyby výměny jsou prostý JSON `{"error": "…"}`:
   `401` chybí/neplatný/zrušený token · `403` požadavek nese hlavičku **`Origin`** (= z prohlížeče, zakázáno) ·
   `403` Headless není pro e-shop aktivní · `503` zkusit později.
3. **Volání:** `Authorization: Bearer <access-token>`. Jeden access token používat pro všechny požadavky, obnovit
   krátce před vypršením. Na `401 UNAUTHENTICATED` jednou vyměnit a zopakovat. **Neměnit token při každém požadavku.**

Rychlý test, jestli je Headless pro e-shop zapnutý (bez tokenu, nic nestojí):
```bash
curl -s -X POST https://<doména>/action/HeadlessApi/token/
# {"error":"Send the merchant token as a Bearer token"} 401  → aktivní
# {"error":"The Headless API is not active for this shop"} 403 → neaktivní
```
⚠️ Volat **kanonickou doménu** (např. `www.supramedex.eu`). Holá doména vrací `301` a POST přes redirect neprojde.

### PHP (Nette) — kostra klienta

```php
final class ShoptetHeadlessClient
{
	private ?string $accessToken = null;
	private int $expiresAt = 0;

	public function __construct(
		private string $shopUrl,        // https://www.example.cz (bez koncového lomítka)
		private string $merchantToken,  // ze secrets, nikdy do logu
		private \GuzzleHttp\Client $http,
	) {
	}

	public function query(string $query, array $variables = [], ?string $language = null, ?string $currency = null): array
	{
		$headers = ['Authorization' => 'Bearer ' . $this->getAccessToken(), 'Content-Type' => 'application/json'];
		if ($language !== null) {
			$headers['X-Language'] = $language;
		}
		if ($currency !== null) {
			$headers['X-Currency'] = $currency;
		}
		$response = $this->http->post($this->shopUrl . '/api/storefront', [
			'headers' => $headers,
			'json' => ['query' => $query, 'variables' => $variables ?: new \stdClass],
			'http_errors' => false,
		]);
		$body = json_decode((string) $response->getBody(), true, flags: JSON_THROW_ON_ERROR);
		// HTTP 200 NEznamená úspěch: vždy zkontrolovat $body['errors'] a u mutací košíku userErrors
		return $body;
	}

	private function getAccessToken(): string
	{
		if ($this->accessToken === null || time() > $this->expiresAt - 60) {
			$response = $this->http->post($this->shopUrl . '/action/HeadlessApi/token/', [
				'headers' => ['Authorization' => 'Bearer ' . $this->merchantToken],
			]);
			$data = json_decode((string) $response->getBody(), true, flags: JSON_THROW_ON_ERROR);
			$this->accessToken = $data['access_token'];
			$this->expiresAt = time() + (int) $data['expires_in'];
		}
		return $this->accessToken;
	}
}
```
Access token v produkci cachovat sdíleně (Nette Cache / Redis) per e-shop, ne per proces.

---

## Volitelné hlavičky

| Hlavička | Význam |
|---|---|
| `X-Language` | jazyk odpovědi, hodnota z `shop.languages[].code` (např. `cs`, `sk`) |
| `X-Currency` | měna cen, hodnota z `shop.currencies[].code` (např. `EUR`) |
| `X-Request-Id` | vlastní ID požadavku (1–128 znaků `A-Za-z0-9._-`), vrací se v odpovědi; uvádět při hlášení chyb |

Neznámý jazyk/měna → HTTP `400 BAD_REQUEST`, dotaz neběží.

---

## Co API umí — přehled schématu

### Query
| Oblast | Dotazy |
|---|---|
| E-shop | `shop` — název, URL, jazyky, měny, kontakt, sociální sítě, **cookie lišta** (`cookieSettings`), věkové potvrzení (`siteAgreement`), `paymentMethods` a `shippingMethods` (jen `id` + `name`) |
| Navigace | `menu(input: {group})` — bez vstupu `header`, dál `footer`, `information`…; `type` určuje, kterým dotazem číst `indexName` |
| Kategorie | `category(indexName)` (popisy, SEO, podkategorie, drobečky), `filteredCategoryProducts` (stránkování, řazení, **filtry** cena/parametry/příznaky/značky/skladem) |
| Produkty | `product(id \| indexName)`, `products(indexNames[])`, `topSellingProducts`, `latestRatedProducts`, `latestCommentedProducts`, `homepageProductsGroup` |
| Produkt — pole | varianty (max 10/stránku), ceny (`current`, `currentWithoutVat`, `discount`), `pricePerUnit`, dostupnost a sklady, obrázky, příznaky, hodnocení + souhrn, související/podobné, soubory, YouTube videa, příplatkové a popisné parametry, záruka, `isOrderable`, EAN/ISBN, rozměry/hmotnost, `orderableAmount` min/max |
| Hledání | `searchProducts`, `searchCategories`, `searchBrands` — **zatím jen shoda v názvu a kódu, řazeno podle názvu**, ne podle relevance |
| Obsah | `page(indexName)`, `section(indexName)` (rubrika blogu + články stránkované), `sectionArticle(indexName)` |
| Košík | `cart(cartId)` |

### Mutation (vždy **jedna mutace na požadavek**, jinak `FORBIDDEN`)
`cartCreate`, `cartProductAdd` (variantId, amount, příplatkové parametry), `cartProductChange` / `cartProductRemove`
(**id položky košíku**, ne varianty), `cartDiscountCouponAdd` / `Remove`, `cartGiftChange`.

### Košík — co vrací
položky s cenou za kus i celkem, slevou a **problémy** (`issues`: `OUT_OF_STOCK`, `INSUFFICIENT_STOCK`,
`BELOW_MINIMUM`, `ABOVE_MAXIMUM`, `NOT_ORDERABLE`…), součty s DPH i bez, uplatněné kupóny
(`FixedDiscountCoupon` / `PercentageDiscountCoupon`), **zbývá do dopravy zdarma** (`freeShipping`),
**minimální hodnota objednávky**, **další množstevní sleva** (`nextVolumeDiscount`), **odhad doručení**
(`estimatedDelivery`), zálohy (`downPayments`), výběr dárku (`giftSelection`) a jednorázový `checkoutUrl`.

### Checkout
- API **nemá mutaci pro vytvoření objednávky**. Zákazník se pošle na `shop.url` + `cart.checkoutUrl`
  (`/action/CheckoutBridge/index/?token=…`) a dokončí nákup v checkoutu Shoptetu.
- `checkoutUrl` je **jednorázový**, platí **10 minut**, každá odpověď s košíkem nese nový. Neukládat, číst těsně
  před přesměrováním. Otevřený podruhé vede jen do košíku e-shopu.
- **Po dokončení objednávky košík zmizí:** `cart` vrátí `null`, mutace vrací `CART_NOT_FOUND`. Je to jediný signál
  „objednávka proběhla" — **kód objednávky ani stav platby API nevrací**, žádná návratová URL ani webhook
  v Headless není (pro detail objednávky použít REST / webhooky REST API).

---

## Co NEumí (stav 2026-12-20)

**Vrací zástupná data, nestavět na tom:** značky (`brand`, `brands`, `brandsByCategory`, `filteredBrandProducts`);
na produktu `gifts`, `discussionPosts`, `filteringParameters`, `xyDiscount`; na variantě `quantityDiscounts`;
v košíku `gifts`. Zástupná data se poznají podle názvů typu `Product brand-nike-page-1-product-0`.

**Chybí úplně** (potvrzeno i KAM Shoptetu, 2026-12):
- **přihlášení zákazníka** → žádné **individuální / B2B ceníky**; ceny jsou vždy pro anonymního zákazníka,
- **vytvoření objednávky a platba mimo checkout Shoptetu**,
- historie objednávek, zákaznický účet,
- detail plateb a doprav (jen `id` + `name`), výdejní místa,
- volba **země doručení / DPH podle země (OSS)** — jen měna přes `X-Currency`.

---

## Chyby

- `errors[].extensions.code` je pro kód, `message` jen pro lidi (mění se). `extensions.requestId` = `X-Request-Id`.
- **HTTP 200 neznamená úspěch.** Chyby při běhu dotazu přijdou s 200. Odpověď může mít zároveň `data` i `errors`
  (chyba s `path` patří jednomu poli).
- **Nenalezeno není chyba:** `category`, `product`, `cart` vrátí `null` bez `errors`.
- **Mutace košíku:** odmítnutá změna = HTTP 200, `cart: null`, důvod v **`userErrors`**. Vždy vybírat `userErrors`
  i `warnings` a neprázdné `userErrors` brát jako selhání.

| Před spuštěním (nic se neúčtuje) | |
|---|---|
| `200 PROJECT_NOT_FOUND` | doména není e-shop nebo Headless není aktivní |
| `200 PROJECT_CONTEXT_UNAVAILABLE` | zkusit později |
| `200 FORBIDDEN` | víc mutací v jedné operaci |
| `400 BAD_REQUEST` | nevalidní JSON, `X-Language`/`X-Currency` |
| `401 UNAUTHENTICATED` | access token chybí/vypršel/je z jiného e-shopu, nebo poslán merchant token |
| `422 GRAPHQL_PARSE_FAILED` / `GRAPHQL_VALIDATION_FAILED` | špatný dotaz |
| `422 COMPLEXITY_LIMIT_EXCEEDED` | dotaz dražší než 20 000 |
| `422 QUERY_COST_OVER_BUDGET` | dotaz dražší než celý rozpočet |
| `429 BUDGET_EXHAUSTED` | počkat `Retry-After` |
| `503 BUDGET_UNAVAILABLE` | zkusit později |

| Po spuštění (HTTP 200, účtuje se) | |
|---|---|
| `VALIDATION_FAILED` | argument mimo `@validate` (např. `perPage: 21`, `amount: 0`) |
| `BAD_REQUEST` | hodnota, kterou e-shop nezná (neznámé `sortBy`, filtr) |
| `NOT_FOUND` | pole bez dat → brát jako chybějící |
| `UNAVAILABLE` | e-shop neodpověděl včas → zkusit později |
| `INTERNAL` | nahlásit s `requestId` |

**Opakovat jen:** `429` po `Retry-After`; `503`, `UNAVAILABLE`, `PROJECT_CONTEXT_UNAVAILABLE` po krátké pauze;
`401` jednou po nové výměně tokenu.

---

## Limity a cena dotazů

- Tělo max **64 KiB**, dotaz max **1 000 tokenů**, běh max **8 s**.
- `perPage` výpisů, hledání, hodnocení, článků **1–20**; `variants` **1–10**; `page` od 1; `limit` ≥ 1 (bez maxima,
  hlídá ho cena); `amount` v košíku ≥ 0.001 (0 → `VALIDATION_FAILED`, řádek odebrat `cartProductRemove`).
- **Cena pole** = `1 + items × (cena vnořených polí)`; `items` = `perPage` / `limit` / počet `indexNames`, jinak 10
  u seznamů. Stránkované pole už násobí, `edges` se nenásobí znovu. Max **20 000** na dotaz.
- **Rozpočet na merchant token** (sdílí ho všechny jeho access tokeny): **8 100 000** bodů, doplňuje se
  **9 000 bodů/s** (prázdný je plný za 15 min). Každý dotaz stojí **min. 70** bodů (≈ 128 nejlevnějších dotazů/s
  trvale). Stav v `extensions.cost` každé odpovědi a hlavičce `X-RateLimit-Bucket-Filling: used/200`.
- Neměnné věci (`shop`, `menu`) cachovat.

---

## Pasti

1. **Do košíku jde vždy varianta.** I produkt bez variant (`hasVariants: false`) má právě jednu. `variantId` brát
   z `variants`, nikdy z `product.id`.
2. **`Money.amount` je řetězec** a formát se liší: katalog `"500.00"`, košík `"500"`. Parsovat jako decimal,
   formátovat sám.
3. **Relativní vs. absolutní URL:** `menu.url`, `page.url`, `section.url`, `sectionArticle.url`, `cart.checkoutUrl`
   jsou relativní (předřadit `shop.url`); `category.url`, `product.url`, `image.src` absolutní.
4. **Neexistuje dotaz na všechny kategorie.** Vstupní bod je `menu`, dál `subcategories`.
5. **`discount` u kupónů** je u fixního `Money`, u procentního `Percent` → v dotazu dát každému alias
   (`fixed: discount { … }`, `percent: discount`), jinak `GRAPHQL_VALIDATION_FAILED`.
6. **`cart.id` je tajemství** — kdo ho zná, čte a mění košík. Držet na serveru v session, ne v URL ani v klientovi.
7. **`sortBy` a filtry nehardcodovat** — číst `sortOptions` a `filters` z odpovědi.
8. **Volat jen ze serveru.** Požadavek s hlavičkou `Origin` je při výměně tokenu odmítnut.
9. **Holá doména přesměrovává** — používat `shop.url` / kanonickou doménu.

---

## Kde je Headless aktivní (ověřeno)

| E-shop | Stav | Ověřeno |
|---|---|---|
| `www.supramedex.eu` (ostrý Supramedex) | ✅ aktivní, merchant token zatím nevytvořen | 2026-12-20 |
| `801401.myshoptet.com` (testovací Supramedex) | ❌ neaktivní (`PROJECT_NOT_FOUND`) | 2026-12-20 |

Na ostrém e-shopu je čtení katalogu i práce s košíkem bezpečná (košík není objednávka). **Dokončení checkoutu
vytvoří skutečnou objednávku.**

---

## Kdo to využívá
- **papirek.app** (mobilní appky pro Shoptet Premium) — rozbor a rozhodnutí v
  `/var/projects/papirek.app/docs/shoptet-headless-storefront-api.md` (větev `dev`).
- **shoptet-design** — Headless jako alternativa k Blank mode: `~/shoptet-design/docs/20-architektura-a-rezimy.md` §9.
