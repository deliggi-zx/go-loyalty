# Pendiente: un cliente puede cambiar su propio saldo de puntos

Estado: **documentado, sin arreglar** (16 dic 2026). Se dejó para un trabajo
aparte por pedido de Diego. Afecta a todas las organizaciones del Supabase
compartido (proyecto `inlmzasbkhngqamduugq`), no solo a Kapusta.

## Qué pasa

La política `points_write` de `public.loyalty_user_points` permite
insertar, modificar y borrar (`for all`) con esta condición:

```sql
using      ((profile_id = auth.uid()) or app_is_org_staff(org_id))
with check ((profile_id = auth.uid()) or app_is_org_staff(org_id))
```

O sea: cualquier usuario con sesión puede hacer, con la anon key pública y
su propio token, algo como

```js
supabase.from('loyalty_user_points').update({ balance: 999999 }).eq('profile_id', miId)
```

y queda con el saldo que quiera, en cualquier organización (si no tiene fila,
la puede insertar). No hace falta la web ni la app: alcanza con llamar a la
API de Supabase.

Relacionado, más chico: la política `tx_insert_signup_bonus` de
`loyalty_transactions` deja que el usuario inserte movimientos
`signup_bonus` a su nombre sin límite de cantidad (el monto tiene que ser el
de la organización). Solo ensucia el historial, porque el saldo no sale de
ahí, pero conviene cerrarlo junto con lo anterior.

## Por qué existe

La web y la app escriben el saldo "como el cliente" (lectura, suma y
escritura desde el lado del cliente, sin función en la base):

- `go-loyalty/lib/loyalty/transactions.ts` → `claimEarnTransaction`
  (QR de caja, SuperElectro): suma al saldo con el usuario logueado.
- `go-loyalty/lib/loyalty/award-points.ts` → `awardPoints`: lo usa el bono
  de bienvenida (como el usuario) y la carga manual del panel (como admin).
- `kapusta-mobile/src/lib/points.ts` → `awardSignupBonus`: bono de
  bienvenida desde la app de iOS.

Si hoy se cerrara la política, esos tres caminos dejarían de sumar puntos.

## Estado de los datos (revisado el 16 dic 2026, solo lectura)

Comparando cada saldo contra la suma de sus movimientos completados:

- kapusta: 4 saldos, **todos coinciden**.
- bike, corner y superelectro: 1 saldo cada una que **no coincide**
  (probablemente datos de prueba cargados a mano; revisar).
- cafeteria-prueba: coincide.

## Cómo recomiendo arreglarlo (en este orden)

1. **Funciones en la base (security definer)**, como ya se hizo con
   `claim_office_qr` (QR de la oficina, ver
   `kapusta-mobile/supabase/office_qr.sql`):
   - `claim_signup_bonus(p_org uuid)`: suma el bono una sola vez. Agregar
     un índice único parcial en `loyalty_transactions (profile_id, org_id)
     where type = 'signup_bonus'` para que sea imposible duplicarlo.
   - `claim_earn_qr(p_token text)`: reemplaza a `claimEarnTransaction`
     (marca el QR de caja como usado y suma el saldo en una sola operación).
   - `award_points_staff(...)`: carga manual del panel; adentro chequea
     `app_is_org_staff(org_id)`.
2. **Cambiar el código para que use esas funciones**: la web (los dos
   archivos de arriba) y la app de iOS (`awardSignupBonus`). La app nueva
   tiene que estar publicada **antes** del paso 3: las versiones viejas
   instaladas seguirían escribiendo directo y su bono de bienvenida fallaría
   (el registro sigue funcionando, solo no suma el bono).
3. **Cerrar las políticas**: `points_write` solo para el equipo
   (`app_is_org_staff(org_id)`), dejando `points_select` como está; y quitar
   `tx_insert_signup_bonus` (lo hace la función).
4. **Auditar los saldos** con la comparación de arriba y corregir a mano
   los que no coincidan.

Riesgo del arreglo: medio (toca la web de todas las organizaciones).
Trabajo estimado: medio día, más el tiempo de publicar la app antes del
paso 3.
