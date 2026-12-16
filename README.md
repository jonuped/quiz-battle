# QUIZ BATTLE

Dansk neon-quiz til storskærm og mobil.

## Funktioner
- Værtsvisning med spilkode og QR-invitation.
- Mobil deltagelse med navn og spilkode.
- Kategorier: Politik, Sport, Film og Musik.
- 15 sekunders timer og 500 point plus hastighedsbonus.
- Resultatliste og vinder.
- Realtime-beskeder via Supabase Broadcast.

## Opsætning
1. Installer Node.js 20+.
2. Kør npm install.
3. Kopiér .env.example til .env.
4. Opret et projekt på https://supabase.com.
5. Find Project URL og anon/public key under Project Settings → API.
6. Indsæt værdierne i .env.
7. Kør npm run dev.

Aktivér Realtime i Supabase-projektet. Appen bruger broadcast-kanaler med navnet quiz-[SPILKODE].

## Udgivelse
Importer repo'et på https://vercel.com/new. Tilføj VITE_SUPABASE_URL og VITE_SUPABASE_ANON_KEY som environment variables, og deploy.

## MVP-status
Dette er en første MVP med et lille indbygget spørgsmålssæt. Før offentlig brug bør point og korrekte svar valideres server-side, og genforbindelse/værtskontrol forbedres.