# AI Decision Log

I used AI tools in three phases of this project:
- **Requirements** — Claude helped me turn the topic into 8 clear acceptance criteria and spot the back-to-back edge case early
- **Implementation** — Claude wrote the backend rules, API, and React frontend
- **Testing** — Claude wrote the test suite, one test per acceptance criterion

I also set up `AGENTS.md` to give AI tools guardrails — for example "keep all rules in the backend" and "do not add OAuth".

---

## Two-tool comparison — Overlap check (AC2 + AC3)

I implemented the overlap check twice: once with Claude, once with Gemini (separately, Gemini did not see Claude's version).

**What I asked:** write a function that rejects overlapping bookings but allows back-to-back ones (booking B can start exactly when booking A ends).

**Both tools gave the same core answer:**
```
aStart < bEnd && bStart < aEnd
```
Using strict `<` means two bookings only clash if they actually share time. If one ends at 10:00 and the next starts at 10:00, they do not clash — which is exactly what AC3 requires.

**The difference was structure, not correctness:**
- Claude split the code into two parts: a validation function (rejects bad input like past times or start ≥ end) and a separate overlap function
- Gemini wrote one compact function but assumed the input was already valid

**Why I kept Claude's version:** the project needs the validation part to satisfy AC4 (reject past bookings) and AC7 (reject invalid times). Gemini's version would have required me to add that myself.

**Evidence:** `backend/test/overlap-comparison.test.js` runs the same 5 edge cases against both versions. All 10 tests pass.

---

## Decision 1 — The overlap rule: which comparison operator? (AC2/AC3)

- **Problem:** should I use `<` or `<=` in the overlap check?
- **Why it matters:** using `<=` would reject back-to-back bookings, which AC3 explicitly allows
- **What AI suggested:** use strict `<` — two bookings overlap only if they share actual time, not just touch at a boundary
- **What I decided:** accepted it — it is exactly right for AC3
- **How I verified it:** two tests check both sides of the boundary — `AC2_overlap_rejected` expects a 409 error for a real overlap, `AC3_back_to_back_allowed` expects 201 when the second booking starts exactly when the first ends. Both pass.

---

## Decision 2 — Storing passwords securely without extra packages (Auth)

- **Problem:** I needed to hash passwords securely but did not want to install bcrypt or similar — it has native binaries that can cause issues on different machines
- **What AI suggested:** use Node's built-in `crypto` module with scrypt — generate a random salt per user, hash the password with it, store `salt:hash` in the database, and use `timingSafeEqual` when checking
- **What I decided:** accepted it — scrypt is a proper password hashing algorithm, no extra package needed, and I can fully explain it
- **How I verified it:** correct password returns true, wrong password returns false, plaintext is never stored. The login is also tested indirectly by all API tests that use admin login.
- **Honest limitation:** scryptSync blocks the server while hashing — fine for this scale, but I would use the async version in a real production app

---

## Decision 3 — A bug AI missed, caught by running the real app

- **Problem:** all tests passed but the server crashed on first real launch with "cannot open database, directory does not exist"
- **Why tests missed it:** the tests use an in-memory database (`:memory:`), so they never create a real file — the broken code path was never executed
- **What AI suggested as fix:** always create the data folder before opening the database file, not only in some branches
- **What I decided:** accepted the fix — but the more important lesson is that passing tests do not mean the app works. I had to actually run it to find this.
- **How I verified it:** deleted the data folder, started the server fresh, it created the folder and started correctly. All tests still pass.
- **Honest limitation:** AI-generated tests can miss real paths. A proper fix would be a test that actually boots the server against a real file, not just memory.
