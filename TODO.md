# TODO — Universal Admin Orders (Supabase)

- [ ] Create Supabase schema plan (orders table + RLS).
- [ ] Implement Supabase client usage in `index.html`:
  - [ ] Add config placeholders (SUPABASE_URL, SUPABASE_ANON_KEY).
  - [ ] Replace `state.orders` rendering with Supabase fetch for Orders tab + overview.
  - [ ] Replace order creation in `placeOrder()` with insert into Supabase `orders` table.
  - [ ] Keep Telegram/WhatsApp behavior unchanged.
- [ ] Ensure Admin sees new orders even on different devices (Admin polling fetches from Supabase).
- [ ] Test workflow:
  - [ ] Customer places order from device A.
  - [ ] Admin open on device B should show it.

