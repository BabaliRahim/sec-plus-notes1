# Dynamic Wall Maze — nədir və nə etmək lazımdır

## Nədir?

- **Dynamic Wall Maze** — hər dəfə **Refresh** basanda **təsadüfi dəyişən** labirintdir.
- 9 fərqli labirint var.
- Hər dəfə eyni kodla **istənilən** labirintdən çıxmaq lazımdır.
- Xəritə ölçüsü: 2000 × 2000 mm
- Başlanğıc mövqeyi sabitdir (aşağı tərəfdə).

---

## Məqsəd

Robotu **Start**-dan **Finish**-ə çatdırmaq.

Finish adətən **qırmızı kvadrat** və ya xüsusi rənglə işarələnir (Down Eye ilə yoxlanıla bilər).

---

## Challenge səviyyələri

| Səviyyə | Tələb |
|--------|------|
| **Level 1** | 1 labirintdən çıx |
| **Level 2** | Kod dəyişmədən 3 labirintdən çıx |
| **Level 3** | Kod dəyişmədən **bütün 9** labirintdən çıx |

---

## Nə etmək lazımdır? (düzgün yanaşma)

**Sabit addım-addım yol yoxdur** — çünki labirint hər dəfə dəyişir.

Lazım olan:

1. **Alqoritm** yazmaq (wall-following və ya "boş yerə get")
2. Sensorlardan istifadə etmək:
   - **FrontDistance** — öndə divar varmı?
   - **Bumper** — divara dəydimi?
   - **Down Eye** — Finish-ə (qırmızı) çatdımı?
3. `forever` + `if/else` ilə davamlı qərar vermək

---

## Tövsiyə olunan məntiq (Right-hand rule)

```
forever
  əgər öndə divar yoxdursa → irəli get
  əgər öndə divar varsa → sağa bax
  əgər sağ boşdursa → sağa dön
  əgər sağ da bağlıdırsa → sola dön (və ya 180°)
  Finish (qırmızı) görsən → dayandır
```

---

## Qısa xülasə

| | |
|--|--|
| **Playground** | Dynamic Wall Maze |
| **Problem** | Labirint hər dəfə dəyişir |
| **Həll** | Sabit yol yox, **ümumi alqoritm** lazımdır |
| **Əsas sensor** | FrontDistance + Bumper + Down Eye |
| **Məqsəd** | İstənilən labirintdən Finish-ə çatmaq |
