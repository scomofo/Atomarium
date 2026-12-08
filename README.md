# Atomarium

An interactive atomic-science course for the desktop browser. Six benches —
five hands-on labs and a final check — take you from building an atom
particle by particle through the history of atomic models, hydrogen's
spectrum, radioactive decay and the gold-foil experiment. Each bench pairs a
short written brief with something you operate yourself.

The course is honest about its models. Where a bench simplifies, the text
says so: the foil bench states that its sampled trajectories demonstrate
deflection and do not predict experimental percentages, and the build bench
refuses to guess a decay mode for nuclide combinations it has no verified
record for.

## The six benches

1. **Build an atom** — Add and remove protons, neutrons and electrons and
   watch the atom figure respond. Protons set the element (hydrogen through
   calcium, Z 1–20), neutrons set the isotope, electrons set the charge.
   Six presets (hydrogen, carbon, oxygen, sodium, chlorine, calcium) load
   known atoms. A stability line reports whether the combination is a listed
   stable isotope, one of the explicitly recorded radioactive cases
   (argon-37, carbon-14), or outside the bench's verified records — it does
   not infer decay from neutron counts. The figure draws electron shells
   from an actual subshell-filling calculation.
2. **Five models** — Dalton's solid sphere (1803), Thomson's plum pudding
   (1904), Rutherford's nucleus (1911), Bohr's energy rungs (1913) and the
   quantum cloud (1926). Each model gets a sketch, the story behind it, and
   two plain verdicts: what it kept and what it dropped.
3. **Light from hydrogen** — Pick a transition between levels n = 1–6 and
   see the photon it produces: energy in eV, wavelength, and where it falls
   on a 50–1600 nm spectrum strip. All 15 transitions are computed from the
   Rydberg relation with the ground-state energy 13.59844 eV. Transitions
   whose photons land off the strip are listed as off-scale with their real
   wavelengths rather than drawn in the wrong place.
4. **Half-life** — A population of 144 atoms decays in real time against a
   6-second bench half-life, plotted as elapsed half-lives pass. Six real
   samples (F-18, Tc-99m, I-131, C-14, Co-60, U-238) show their actual
   half-lives, decay modes, daughters and uses — with the caveat that on
   this bench U-238 ticks as fast as fluorine, which the universe does not
   allow.
5. **Gold foil** — Tap to fire alpha particles at a gold nucleus at a chosen
   height and energy. Trajectories are integrated with adaptive
   velocity-Verlet steps under Coulomb repulsion (no drawn-radius collision
   shortcut), and outcomes are classified as straight through or bounced
   back. Energy conservation in this integrator is test-checked to within
   0.2%.
6. **Check yourself** — Eight questions drawn from the benches, no timer.
   Every answer, right or wrong, shows the reason. Your best score and
   attempt count are kept.

## Progress

The header tracks how many of the six benches you have visited. Course
state (benches seen, best check score, attempts) persists in the browser's
localStorage under `atomarium-course` via a Zustand persisted store, and
can be reset from the course home. Nothing is sent to a server.

## How it works

- `src/lib/course-data.ts` — all course content as typed data: the station
  list, the 20 elements with their stable-isotope mass numbers, the build
  presets, the five model write-ups, the six decay samples and the eight
  check questions with answers and explanations.
- `src/lib/physics.ts` — the calculations: subshell configuration and shell
  layout for the atom figure, hydrogen level energies, transition photons
  and spectral bands, approximate wavelength-to-color mapping, charge/ion
  wording, and the Coulomb scattering integrator and classifier.
- `src/lib/isotopes.ts` — the stability line. Stable isotopes come from the
  element table; decay text exists only for the two explicitly recorded
  cases, with sources noted in `docs/curriculum-corrections.md`.
- `src/components/atom-figure.tsx` — the SVG atom drawing shared by the
  benches.
- `src/components/labs/` — one component per bench: `build-lab.tsx`,
  `models-lab.tsx`, `light-lab.tsx`, `decay-lab.tsx`, `foil-lab.tsx`,
  `check-lab.tsx`.
- `src/components/course.tsx` and `bench.tsx` — the course shell: syllabus
  home, per-bench layout with brief and notes, and next-bench navigation.

All diagrams are native SVG or canvas. Motion is brief and tied to
interaction; reduced-motion preferences disable the decorative transitions
(see `docs/visual-style-pass.md`).

## Run it

```sh
npm ci
npm run dev   # Vite dev server, port 5173 by default
```

Desktop is the target; the layout is responsive but mobile-specific work is
not a project requirement. Ports are configurable without editing code:
`PORT` takes precedence, then `DEV_PORT` (dev) / `PREVIEW_PORT` (preview),
then a `--port` flag passed through npm, e.g.
`npm run dev -- --port 5300`. An explicitly requested port that is occupied
fails clearly; otherwise the launcher picks the next available port.
`startup.sh` starts the dev server in the background. See
`docs/dev-launcher.md` for the shared launch contract.

Other scripts:

```sh
npm run build        # production build, then database migrations
npm run preview      # serve the built output (port 4173 by default)
npm run typecheck    # tsc --noEmit
npm run lint         # ESLint
npm test             # Node test suites (see below)
npm run check:auth   # auth invariant check
```

## Stack and scaffold

Atomarium is a single-route TanStack Start / React 19 app (Vite, Tailwind
CSS 4, Zustand). The route at `src/routes/index.tsx` renders the course
shell, which switches between home and the six benches in client state —
there are no per-bench URLs.

The repository also carries the Grok App Builder scaffold it was exported
from, which the course itself does not use at runtime (the curriculum runs
without a database):

- `src/lib/auth/` — Better Auth wiring (email/password and Grok sign-in),
  session gates and a PGLite dialect, with the schema in
  `migrations/auth/0001_auth.sql`.
- `src/lib/app-data/` — per-user data helpers and connector-readiness code.
- `src/lib/multiplayer/` — a peer-to-peer helper (`p2p.ts`).
- `scripts/` — the dev launcher, preview manager, PWA plugin, brand-asset
  check and migration tooling.

## Files

```
src/
├── routes/index.tsx          # the single route; renders the course
├── components/
│   ├── course.tsx            # syllabus home and bench switching
│   ├── bench.tsx             # per-bench layout and navigation
│   ├── atom-figure.tsx       # shared SVG atom drawing
│   └── labs/                 # build, models, light, decay, foil, check
├── lib/
│   ├── course-data.ts        # stations, elements, models, decays, questions
│   ├── physics.ts            # configurations, transitions, scattering
│   ├── isotopes.ts           # stability line from verified records only
│   ├── store.ts              # persisted course progress (Zustand)
│   ├── auth/, app-data/, multiplayer/   # builder scaffold
├── router.tsx, routeTree.gen.ts, styles.css
scripts/                      # launcher, preview, PWA, migrations, and
                              # curriculum.test.mjs (below)
docs/
├── curriculum-corrections.md # the Oct 2026 science-correction pass
├── visual-style-pass.md      # illustration and motion pass
└── dev-launcher.md           # port selection and server-reuse contract
migrations/auth/              # Better Auth schema
```

## Checks

`scripts/curriculum.test.mjs` runs the actual TypeScript course code and
pins the science the benches teach:

- the stability line distinguishes the recorded electron-capture and
  beta-minus cases from stable isotopes and from unknown combinations;
- all 15 selectable hydrogen transitions produce finite, positive photon
  values matching the Rydberg formula to within 1e-12, with exactly 4 of
  them off the 50–1600 nm strip;
- head-on alpha particles turn around under Coulomb repulsion at all three
  offered speeds while conserving energy to within 0.2%.

`docs/curriculum-corrections.md` records the October 2026 correction pass
behind these tests: the neutron-count heuristic was replaced with explicit
records, the drawn-radius foil collision was replaced with the Verlet
integrator, and out-of-range infrared photons were taken off the strip.
`npm test` additionally runs the scaffold suites under `scripts/` and the
app-data/auth TypeScript tests. The `Dev launcher` GitHub Actions workflow
runs the launcher-focused tests on Linux and native Windows.

Exported from a Grok App Builder project.
