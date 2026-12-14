# Cerințe – react-basics

## 1. Scop
O aplicație React prin care se învață, pas cu pas, toți termenii și conceptele obligatorii pentru a înțelege React și a construi aplicații cu el.

## 2. Public țintă
Dezvoltatori începători în web, care cunosc alte limbaje (de ex. Java), dar **nu** au experiență cu JavaScript sau React. Explicațiile folosesc analogii Java ↔ JavaScript/React acolo unde ajută.

## 3. Mod de lucru (ghidat)
- Codul **nu** se generează din start. Agentul ghidează, iar codul se scrie împreună, concept cu concept.
- Pentru fiecare concept se parcurg, în ordine:
  1. Explicație scurtă (ce este, de ce există).
  2. Analogie cu Java (unde este cazul).
  3. Exercițiu mic, propus de agent, încercat mai întâi de cursant.
  4. Implementare împreună în aplicație.
  5. Verificare: cursantul poate explica conceptul și rula rezultatul.
- Nu se trece la conceptul următor până când cel curent nu este înțeles.

## 4. Curriculum (ordine propusă)
1. Setup: Node.js, npm, Vite, structura proiectului.
2. JavaScript esențial pentru dezvoltatori Java: `let`/`const`, funcții arrow, destructuring, spread/rest, module ES, metode de array (`map`, `filter`, `reduce`), `async`/`Promise`.
3. JSX.
4. Componente și props.
5. State (`useState`).
6. Evenimente.
7. Randare condiționată și liste (`key`).
8. Formulare controlate.
9. `useEffect` și ciclul de viață.
10. Preluare de date (fetch).
11. `useRef`.
12. Context (`useContext`).
13. `useReducer`.
14. Hook-uri personalizate (custom hooks).
15. Routing (React Router).
16. Performanță (`memo`, `useMemo`, `useCallback`).
17. Testare de bază.
18. Build și deploy.

## 5. Cerințe pentru aplicație
- O singură aplicație, în care fiecare concept are propria secțiune/pagină demonstrativă.
- Componente funcționale și hook-uri; fără componente de tip clasă.
- JavaScript implicit; TypeScript poate fi introdus ulterior, ca decizie separată.
- Fiecare concept are un criteriu „gata": exemplul rulează și cursantul îl poate explica.

## 6. Documentație și limbă
- `docs/requirements.md` (acest fișier) rămâne în limba română.
- `AGENTS.md` și `README.md` sunt în engleză.
- `AGENTS.md` este fișierul principal de instrucțiuni; toate convențiile se scriu doar acolo.
- `CLAUDE.md` și `.github/copilot-instructions.md` conțin doar o referință către `AGENTS.md`, fără a-i copia conținutul.
- Răspunsurile agentului către cursant sunt în română; codul și comentariile din cod sunt în engleză.
