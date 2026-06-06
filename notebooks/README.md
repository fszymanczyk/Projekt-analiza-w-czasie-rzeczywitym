# Producent zdarzen Kafka

Projekt realizuje czesc odpowiedzialna za dane wejsciowe, generatory zdarzen i producentow Kafka.

## Zakres

- struktura danych produktow, sprzedazy i dostawcow,
- przykladowa baza produktow w `data/products.json`,
- generator sprzedazy w czasie rzeczywistym,
- wysylanie zdarzen do topikow Kafka.

Producent nie aktualizuje stanow magazynowych i nie tworzy zlecen zakupu.
## Topiki Kafka

| Topik | Zawartosc |
| --- | --- |
| `products` | migawki produktow |
| `suppliers` | migawki dostawcow |
| `sales` | zdarzenia sprzedazy |

## Uruchomienie

Instalacja zaleznosci:

```bash
pip install -r requirements.txt
```

W srodowisku Docker/JupyterLab uzyj adresu brokera `broker:9092`.
Topiki mozna utworzyc przez Pythona, bez narzedzia `kafka-topics.sh`:

```bash
python -m producer.create_topics --bootstrap-servers broker:9092
python -m producer.main --bootstrap-servers broker:9092 --scenario normal
```

Jesli chcesz widziec zdarzenia w terminalu podczas wysylania do Kafka:

```bash
python -m producer.main --bootstrap-servers broker:9092 --scenario normal --events 20 --interval 1 --print-events
```

Przyklady scenariuszy:

```bash
python -m producer.main --dry-run --scenario normal --events 20
python -m producer.main --dry-run --scenario demand_spike --events 20
```

## Struktura zdarzen

Kazde zdarzenie zawiera `event_id`, `event_type`, `event_time` oraz pole `scenario`.

Przykladowe typy:

- `sale` - sprzedaz produktu, lacznie z cena, liczba sztuk, kanalem i wartoscia transakcji,
- `product_snapshot` i `supplier_snapshot` - dane referencyjne.

## Scenariusze

- `normal` - losowa sprzedaz produktow, zwykle ilosci od 1 do 4 sztuk,
- `demand_spike` - zwiekszony popyt na drozsze produkty, zwykle ilosci od 3 do 12 sztuk.

Scenariusz wybiera sie recznie parametrem `--scenario`. Producent nie wykrywa jeszcze wzrostu popytu samodzielnie - generuje taki strumien po wybraniu scenariusza.

## Dalsze moduly

- przetwarzanie magazynu powinno czytac `products` i `sales`, utrzymywac aktualny stan oraz generowac alerty niskiego stanu,
- prognozowanie sprzedazy powinno analizowac `sales`,
- zlecenia zakupu powinny powstawac na podstawie aktualnego stanu magazynu, tempa sprzedazy i danych dostawcow.
