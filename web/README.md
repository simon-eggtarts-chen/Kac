# Kac drum viewer

Draw a drum (a polygon, a freeform curve with holes, or a formula r = f(θ)), compute its Dirichlet eigenmodes, and look at them as level curves
(2D) or as surfaces over the domain (3D), optionally oscillating in time according to
the wave equation.

Live: https://simon-eggtarts-chen.github.io/Kac/web/

## Two ways to run it

The computation is always `solver.py` (numpy + scipy). Only where it runs differs.

**On the website (GitHub Pages).** There is no server, so the page runs `solver.py` and
`reconstruct.py` inside the browser with [Pyodide](https://pyodide.org) (CPython, numpy and scipy compiled
to WebAssembly, loaded from the jsDelivr CDN). The first visit downloads about 30 MB;
the browser caches it afterwards. Solving is slower than native Python (expect a few
seconds for the default mesh). The runtime starts loading as soon as the page opens, and
the panel shows its status.

**Locally, with native Python** (faster, works offline):

```
python -m pip install -r requirements.txt
python serve.py
```

This opens http://127.0.0.1:8000. On Windows you can double-click `run_windows.bat`.
The page notices the local server and sends the polygon to it. To try the in-browser
engine locally (the same code path as the website), open
http://127.0.0.1:8000/?engine=pyodide.

## Using it

The page is three steps, chosen at the top of the side panel. Each step shows only its own
controls; rarely needed settings sit under **Advanced** (or, in the bottom bar, under
**Settings** and **Nonlinearity**), and the mathematics behind a label is in its tooltip (ⓘ)
and in **Help**.

1. **Draw** the drum: Polygon, Freeform or Formula, starting from an example picture or from
   scratch. Advanced: number of modes, mesh resolution, snap to grid. **Compute modes**
   solves the drum and moves on to step 2.
2. **Listen**: the modes are listed in the panel (each with its pitch relative to mode 1; the
   eigenvalue is on hover). The drum starts at rest, flat in 3D too; clicking a mode shows it,
   clicking it again puts it away, and the bar at the bottom plays the selected one. A mode on its
   own rings on without fading, as if driven. **Tapping the drum** (in 2D or 3D) strikes it
   instead: it rings and fades (below, Sound). **Settings**
   holds speed, contour levels, colour fill (3D: height, mesh lines, reset view), volume and
   the pitch readout; **Nonlinearity** opens the φ³/φ⁴ interaction.
3. **Rebuild** reconstructs the drum from (ω, Λ) and states the result in one sentence;
   **Details** has the full numbers. Advanced: N, φ³ or φ⁴ data, what is drawn, and the
   best-fit polygon. The inset (bottom right) shows the result in its own chart.

Going back to step 1 edits the drum; the modes are computed again afterwards. Steps 2 and 3
are free to switch between.

**Draw** has three modes, switched at the top of the panel. Each keeps its own drum and
its own undo history.

- **Polygon**: click to place vertices (below).
- **Freeform**: the drum starts as the unit disk. Its boundary is a smooth curve through
  handles: between two handles it blends the circles through neighbouring handles, so
  handles on a circle give exactly that circle, and the curve has continuous tangent and
  curvature at smooth handles.
  - **Drag the boundary** anywhere to bend it through a new handle; **drag a handle** to move it.
  - **Click the boundary** to add a corner; **click a handle** to toggle smooth/corner.
    Between two corners the boundary is straight.
  - **Double-click** inside to make a small hole (radius a tenth of the drum's size, or less
    near the boundary); holes are then edited like the boundary.
  - **Right-click** a handle (or hover and press Delete) to delete it, or a hole's boundary
    to delete the hole. **Shift-drag** the outer boundary to move the whole drum, or a hole's
    boundary to move the hole.
  - Presets include an annulus, a stadium, a half disk, and the polygon from Polygon mode.
  - **✎ Draw by hand**: the next drag draws a new outline (`freeform.loopFromStroke`). The
    stroke is resampled at 480 points; turns sharper than 60° over about 1.5 % of its length
    become corners, and smooth handles are placed about 1/24 of its length apart. If the
    ends are further apart than 4 % of the length, a straight edge joins them (both ends
    become corners). A stroke that crosses itself is refused. The tool then switches off.
- **Formula**: type the radius r = f(x) at angle x ∈ [0, 2π].
  - The page shows the graph of f, Desmos style, and the drum beside it.
  - Formulas may use + − * / ^, implicit products (2x, 3cos(x)), |…|, pi, e, the usual
    functions (sin … atan, exp, ln, sqrt, abs, min, max, mod, floor, …), and piecewise
    definitions `{x < pi: 1, 0.6}`.
  - Every top-level term `a·bump(x, c, w)` or `a·spike(x, c, w)` of f is a handle on the
    graph at (c, f(c)), with `bump(x, c, w) = exp((cos(x − c) − 1)/w²)` and
    `spike(x, c, w) = max(0, 1 − |x − c|/w)` (distance round the circle).
    - Dragging a handle moves c sideways and sets a so that the curve passes through the
      pointer; the formula text is rewritten for that term only.
    - Dragging the curve anywhere else adds a new term there and drags its handle (a bump;
      with Shift, a spike).
    - Right-click a handle to remove its term. The scroll wheel over a handle sets that
      term's width; elsewhere it sets the width of new terms.
  - Kinks and jumps of f become corners of the drum. A jump makes the boundary run along
    the ray.
  - If f is zero or negative somewhere, the drum uses r = f − min f + 1, whose smallest
    value is 1; the graph shows it dashed. If f(0) ≠ f(2π), the boundary is closed by a
    straight edge along the ray x = 0, with a corner at each end. A warning under the
    formula says when either is done.
  - **Type f(x) | Sliders** switches between typing f and setting it by its Fourier
    series, f(x) = a₀ + Σ Aₙ cos(n(x − φₙ)), n = 1 … N, with a slider for each coefficient.
    a₀ is the mean radius; it alone gives a disk. Aₙ ≥ 0 is the strength of the n-lobed
    wobble (A₃ a rounded triangle, A₅ a five-petal flower), and φₙ ∈ [0, 360°/n) turns it.
    - N (1–24) sets the number of slider rows; raising it adds zero terms, lowering it drops
      the top ones.
    - The sliders write the formula text (read-only in this form), so the graph, the
      repairs and the solver are the same as for a typed formula. Handles are off.
    - Switching from a typed formula (or loading a preset, Reset, Undo) keeps its first N
      Fourier terms, computed from 2048 samples. A note gives the rms difference from f
      when it is above 0.2 % of the mean radius. Switching back to Type f(x) without moving a
      slider restores the typed formula exactly; otherwise the series stays, as text.
    - Dragging the curve works as for a typed formula, with the coefficients following. A
      drag adds a·K(x − c), where K is the N-term cosine series of a bump (or, with Shift,
      a spike) of width w, scaled so that K(0) = 1. a = y − f(c) then makes the curve pass
      exactly through the pointer, and sideways the pointer moves c. The width is at least
      2.2/N, below which the cut-off terms would leave visible ripples; the wheel sets w,
      and the label says when N limits it. The added bump is shown at the bottom of the
      graph, with its ripples.

Moves that would make a boundary cross itself, or a hole leave the drum, are refused. The
reconstruction and the polygon fit work the same way for all three modes. The
reconstruction's gold curve traces the outer boundary only: for a drum with holes, the
points avoid the holes, but no inner curve is drawn.

Polygon mode:

- **Click** to add vertices; the polygon closes itself. A dashed preview shows where the
  next vertex goes: between the last and the first vertex, or, if that would make the
  boundary cross itself, into the edge where it fits with the least added perimeter.
- **Click an edge** to insert a vertex on it, **drag** a vertex or an edge to move it,
  **right-click** a vertex (or hover and press Delete) to remove it. Changes that would
  make the boundary self-intersect are refused.
- **Double-click** inside the polygon to make a triangular hole (circumradius a tenth of
  the polygon's size, or less near an edge). Holes are edited like the polygon; right-click
  a hole's edge to delete the hole. **Shift-drag** moves a hole, or on the polygon, the whole
  drum. A polygon without holes is sent to the solver exactly as before.
- **Drag** empty space to pan, **scroll** to zoom. Snap rounds vertices to the minor grid.
  Ctrl+Z / Ctrl+Y undo and redo.
- **Compute modes** meshes the drum and computes the requested number of modes. The list in
  the panel shows each mode with a thumbnail (↑/↓ step through it). **1 Draw** goes back to
  editing.
- **2D / 3D** switches between level curves on the plane and the surface z ∝ u_n(x, y)
  over the domain (drag to rotate, right-drag to pan, scroll to zoom).
- **▶** (or space) plays u(x, t) = u_n(x) cos(√ω_n t). The clock is scaled so that mode 1
  has a 2-second period at 1× speed; ratios of frequencies between modes are exact. In 2D
  the level curves are drawn at fixed values of the displacement, so they contract onto
  the nodal lines and expand again as the amplitude passes through zero.

## The φ³ and φ⁴ interactions

The **interaction** switch (under **Nonlinearity** in the bottom bar) adds the self-interaction of the action
∫ (½φₜ² − ½|∇φ|² − (λ/p!) φᵖ) with p = 3 or 4 (the **φ³ / φ⁴** buttons), so the membrane
obeys

  φₜₜ − Δφ + (λ/6) φ³ = 0 (φ⁴)  or  φₜₜ − Δφ + (λ/2) φ² = 0 (φ³),  φ = 0 on ∂Ω,

started from the selected mode, φ(x, 0) = A u_j(x)/max|u_j|, φₜ = 0. In the eigenbasis,
φ = Σ a_n(t) u_n, the φ⁴ equation reads

  a_l'' + ω_l a_l + (1/6) Σ_ijk Λ_ijkl a_i a_j a_k = 0,  Λ_ijkl = λ ∫ u_i u_j u_k u_l dx,

and the φ³ one a_l'' + ω_l a_l + (1/2) Σ_ij Λ_ijl a_i a_j = 0 with Λ_ijl = λ ∫ u_i u_j u_l dx,
truncated to the computed modes.

- The force is evaluated on the mesh with the same quadrature weights that
  `solver.vertex_tensor` and `solver.cubic_vertex` use for Λ, so it equals the Λ
  contraction exactly.
- Time stepping is Strang splitting: an exact harmonic rotation of every mode and a
  nonlinear kick (symplectic; exact for λ = 0).
- The panel reports the energy that has moved to other modes, the interaction energy and
  the energy drift of the integrator; the bars show the energy of each mode (√ scale).
- The default λ shifts the frequency of mode 1 by about 5 % at A = 1, by a single-mode
  estimate. For φ³ the shift is a second-order effect and comes out larger with all modes
  (about 9 % on the square).
- The φ³ potential is unbounded below: from about twice the default amplitude (or λ) the
  field escapes over the barrier towards φ → −∞ in finite time. The run stops there, the
  time cannot be moved past it, and the panel says so.
- p and λ also set the vertex used by the reconstruction.

## Sound

**Toggle Sound** (in the bottom bar; the volume is under Settings) plays the drum through the speakers while
the animation runs (`js/audio.js`, Web Audio; the first click turns the audio on, as
browsers require).

- Every mode is a sine tone at f_n = K √ω_n. K is the same for every drum, as for one
  membrane of fixed tension and density, and puts mode 1 of the unit disk at 150 Hz. So a
  drum twice as large sounds an octave lower, and at equal area the shape sets the pitch.
  For example, the L-shape (three unit squares) has f₁ = 194 Hz, and a 2 × 2 square 139 Hz.
- If mode 1 would fall below 80 Hz, the whole spectrum is raised just enough to bring it
  to 80 Hz. If mode 40 would rise above 4 kHz, it is lowered just enough to bring it to
  4 kHz. All frequency ratios are kept, and the panel says by how much, e.g. for a 10 × 10
  square "f₁ = 28 Hz: raised 18.4 semitones to 80 Hz". The first 40 modes span less than
  a factor of about 6 for any drum (Weyl's law with Faber–Krahn), so one shift always
  suffices.
- Without the interaction only the selected mode sounds: a pure tone. It does not fade: a
  single mode rings on, as if driven at its own frequency.
- **Tapping the drum** (Listen, 2D or 3D) strikes it at x₀ instead. The mallet sets every mode
  in motion with the initial velocity bₙ = e^(−τωₙ) uₙ(x₀): an impulse at x₀, smoothed over
  the mallet's contact (a soft mallet has a large τ and hardly reaches the high modes; under
  Settings, τ runs from 1/(4ω₁) for the softest to 1/(3ω₄₀) for the hardest). Each mode then
  decays at its own rate σₙ = α + βωₙ (Rayleigh damping), with α and β set so that mode 1
  rings for the **Ring-out** time T (under Settings) and mode 40 for T/6.
  - Without the interaction, the strike is heard at its true pitch and speed: a one-shot
    sum Σ (bₙ/√ωₙ) e^(−σₙt) sin(2πfₙt) (`DrumSound.strike`). The picture shows the same
    motion slowed down as usual, but its fading is slowed less (each mode fades as
    e^(−σₙν₁t/(5π)) in animation time, so mode 1 fades over about 2.5 T periods), so
    the drum is seen to ring for a few periods instead of fading within one.
  - With φ³ or φ⁴, the strike starts the nonlinear dynamics from the struck shape (peak
    amplitude A), damped in the same way, and the sound follows that run (each tone as loud
    as its mode's share of the starting energy), so the timbre changes as it fades.
  - ⟲ strikes the same place again; picking a mode goes back to that mode.
- With φ³ or φ⁴, each tone is as loud as its mode's share of the energy, and its pitch
  follows the frequency shift that the interaction causes. The shift is measured from the
  phase advance of the mode against the linear one, averaged over one period. The drum
  warbles as energy moves between modes, and the speed slider sets how fast. On the
  L-shape at the default λ, mode 1 sounds 3.5 % sharp (φ⁴, A = 1; 54 % at A = 5) and about
  12 % flat with φ³.

## Reconstructing the drum from (ω, Λ)

**Rebuild the drum** (step 3) computes Λ_ijkl for i, j, k, l ≤ N and
passes only the eigenvalues ω₁ … ω_N and Λ to `reconstruct.py`, which never sees the mesh,
the eigenfunctions or the polygon. Λ is stored as its distinct entries, a
N(N+1)/2 × N(N+1)/2 "pair matrix".

With **φ³** the data are instead the cubic vertex Λ_ijk = λ∫u_i u_j u_k for i, j, k ≤ N
(stored as an N(N+1)/2 × N matrix), and `reconstruct.reconstruct_cubic` runs the paper's
procedure with q = 1 on them directly. Nothing is contracted.

1. **Points.** The vertex operators are the N × N matrices V_k = (Λ_ijk)_ij. The states
   are the local maxima of T(v) = Λ(v, v, v) = λ∫ψ_v³ on the unit sphere, found from 3N
   random starts by power steps v ← Λ(v, v, ·)/|Λ(v, v, ·)| and Newton steps on the
   sphere. The point of a state is its array of expectation values
   ξ_k = ⟨ψ|V_k|ψ⟩ = Λ(v, v, k) = λ∫ψ² u_k. At a maximum ξ = T(v)·v. Unlike the φ⁴
   rank-one arrays, ξ keeps its scale λ|u(x)|.
2. **Heat kernel and coupling.** k_t(ξ, η) = Σ_k e^{−tω_k} ξ_k η_k, which is λ² p_t(x, y)
   for exact points. λ̂ is the sup over the points of (4πt k_t(ξ, ξ))^½. Each point is
   smeared over ψ², so 1/k_t(ξ, ξ) ≈ 4π(t + τ)/λ² is fitted by a line at
   tω_N ∈ {1.5, 2, 3}, and λ̂ is the largest λ_r. The local distances use the normalised
   pairing, corrected near the boundary as for φ⁴ (step 3 there).
3. **Distance to the wall.** d²(s) = −s log(1 − 4πs k_t(ξ, ξ)/λ̂²) with s = t + τ. δ̂ is
   read off in each point's own time window (see "Wall distances and the time window"
   below) and returned as `wall_distance`. The chart's correction and the disks use instead
   the line through d²(s) at tω_N ∈ {1.5, …, 8}, extrapolated to s = 0. That value keeps the
   early-time excess of d (about 0.1 wavelength near the boundary), and the φ³ states lie
   about that much farther from the boundary in the chart than their peak does, so disks of
   radius δ̂ would fall short of it. Unlike φ⁴, no free amplitude is fitted.
4. **Embedding and boundary** as for φ⁴ (steps 4–5 below).

- φ³ data fix λ only up to its sign, so λ > 0 is the convention.
- Test results, λ = 2.5, seed 0. λ̂ error first; then the Hausdorff distance as a fraction
  of the diameter, with φ⁴ in brackets:

  | drum | N = 60 | N = 100 |
  |---|---|---|
  | L-shape | −0.4 %; 0.032 (0.052) | +0.1 %; 0.032 (0.034) |
  | 6-gon | −0.2 %; 0.056 (0.079) | +0.1 %; 0.053 (0.055) |
  | star | −0.0 %; 0.075 (0.097) | +0.2 %; 0.065 (0.073) |
  | kite | −0.2 %; 0.091 (0.259) | +0.4 %; 0.065 (0.068) |
  | rectangle | −0.3 %; 0.051 (0.038) | +0.1 %; 0.030 (0.028) |
  | disk | −0.3 %; 0.032 (0.010) | +0.1 %; 0.017 (0.018) |
  | annulus 0.45 < r < 1 | −1.3 %; 0.040 (0.029) | −0.1 %; 0.015 (0.032) |

  Over seeds 0–1 at N = 60 the Hausdorff distances vary by up to ±0.03.
- Time: N = 150 on the L-shape takes 8 s natively (φ⁴: 28 s), almost all of it in the
  search for the points.
- The polygon fit checks a candidate against the cubic entries Λ_nnm directly, with the
  sign of each u_m matched (it is a choice of basis). On the L-shape it recovers the
  vertices to 1·10⁻³ of the diameter.

For **φ⁴** the steps follow the notes:

1. **Coupling**: λ = lim 4πt Σ_k e^{−tω_k} Λ_iikk, with the missing tail k > N replaced by
   its local Weyl value and the O(t^{3/2}) boundary bias extrapolated away.
2. **Characters**: the T_kl = (Λ_ijkl/λ)_ij are compressions of multiplication by u_k u_l.
   With finitely many modes they do not commute, so characters are approximated by the
   local maxima of Q(v) = Λ(v, v, v, v) on the unit sphere of ℝ^N (the tensor power method,
   which does converge in finite dimension, finished by Newton steps on the sphere once it
   is close to a maximum): each maximiser is a band-limited state concentrated near one
   point x, and v vᵀ is the character E(x) smoothed at the shortest retained wavelength.
3. **Distances**: k_t(ξ, η)² = Σ_kl e^{−t(ω_k+ω_l)} ξ_kl η_kl = p_t(x, y)²; the normalised
   ratio gives |x − y|² ≈ −4(t + τ) log(p_t(x,y)/√(p_t(x,x) p_t(y,y))) for neighbouring
   points, at t = 8/ω_N. Near the boundary this is corrected with the wall distances of
   step 5, which are therefore computed first (as in the paper, where Step 3 precedes
   Step 4): one smoothing time τ for all states, from the deepest quarter (near the
   boundary p_t(x,x) is lowered by the boundary itself, and read as a smaller τ it shortened
   the distances), and the one-wall image factor divided out. For a straight wall the mirror
   image y* of y has |x − y*|² = |x − y|² + 4δ_xδ_y, so the normalised ratio is
   e^{−|x−y|²/4s}·(1 − e^{−δ_xδ_y/s})/√((1 − e^{−δ_x²/s})(1 − e^{−δ_y²/s})), s = t + τ.
4. **Embedding**: the points are placed in the plane by least squares on the local distances
   (stress majorisation), started from two charts: the local neighbourhoods embedded
   separately and glued over their overlaps by eigenvector synchronisation of their
   reflections and rotations, and Isomap; the fit with the smaller misfit is kept. Isomap
   alone fails on strongly non-convex drums even with exact distances. The result is fixed
   up to a rigid motion. A parametric bootstrap (the local distances perturbed by their
   typical error, about 5 %, and re-embedded five times) gives each point's uncertainty;
   points that move by more than half a wavelength are drawn with red rings, and if a tenth
   of the points or more do, the panel warns that the data do not determine the shape at
   this resolution.
5. **Boundary**: each point's distance to the boundary is read off from its heat diagonal in
   the time window that its own data select (below; the finite-time form of van den Berg's
   dist² = −lim t log(1 − 4πt p_t(x,x))), with the amplitude and smoothing time of the
   states calibrated once on the deepest points. The boundary is drawn as the envelope of
   the inscribed disks; clusters of disks less than a tenth of a wavelength apart are joined
   by a bridge, a rule that does not depend on how the chart is placed on the drawing grid.

### Wall distances and the time window

With N modes no limit t → 0 can be taken, so the distance to the wall is read off at
finite times. For each point, d(s)² = −s log(1 − h) with s = t + τ and h the normalised heat
diagonal (h = (4πt)^{d/2}k_t/λ̂² in the paper's notation) is computed at 18 times, tω_N
from 1.5 to 24 on a geometric grid (`reconstruct.wall_distances`). Near one straight wall
d(s) is constant (method of images). In the data it falls at early times, where the
smearing of the states dominates, and again at late times, where a second wall or a corner
is felt. So each point uses the flattest stretch of log d against log s: the neighbouring
pair of times with the smallest slope, extended while the slope stays below
max(0.04, twice that slope). δ̂ is the median of d over that stretch. A point where the wall
is never felt (1 − h ≤ 0.02 at every time) gets the cap 2√(t_max + τ), a lower bound.
This replaces the window that was fixed for all points (2, 4, 8, 16/ω_N for φ⁴).

Tests (λ = 2.5, seed 0, ten drums: L-shape, 6-gon, star, kite, rectangle, 3 × 0.6 strip,
disk, annulus, annulus with an off-centre hole, rectangle with a triangular hole; the true
positions are the peaks of the states on the mesh, used only for these checks):

- **Wall distances**, points within a wavelength of the boundary, N = 60, median error
  [quartiles] in wavelengths:

  | | rectangle | L-shape | star |
  |---|---|---|---|
  | φ⁴, fixed window (one-wall fit) | +0.03 [−0.02, +0.05] | +0.04 [+0.01, +0.09] | +0.00 [−0.12, +0.10] |
  | φ⁴, adaptive window | −0.01 [−0.04, +0.02] | −0.02 [−0.05, −0.00] | −0.03 [−0.06, +0.02] |
  | φ³, extrapolation | +0.14 [+0.00, +0.17] | +0.14 [−0.01, +0.18] | +0.16 [−0.00, +0.20] |
  | φ³, adaptive window | +0.01 [−0.03, +0.02] | +0.01 [−0.02, +0.03] | +0.03 [+0.02, +0.06] |

  In the concentric annulus no point is far from a wall, the φ⁴ amplitude is calibrated
  too low, and the adaptive φ⁴ distances come out 0.15 wavelengths long.
- **Local distances**, φ³, N = 60, median relative error against the true distances of the
  states' centres of mass:

  | | across the wall | along the wall | interior | spread (quartiles) |
  |---|---|---|---|---|
  | before | −9 % | −7 % | +2 % | 10 % |
  | one smoothing time | −6 % | −3 % | +2 % | 7 % |
  | and the image factor | +3 % | −0.5 % | +2 % | 3 % |

  (Rectangle; the L-shape and the star are within a per cent of these.) Without the
  correction the chart pulled the points near the boundary about 0.15 wavelengths inwards.
- **Boundary**, Hausdorff distance over the diameter (median and mean over the ten drums)
  and mean distance over the diameter (median):

  | | before | now |
  |---|---|---|
  | φ⁴, N = 60 | 0.063, 0.083; 0.017 | 0.045, 0.069; 0.011 |
  | φ⁴, N = 100 | 0.050, 0.064; 0.012 | 0.033, 0.040; 0.010 |
  | φ³, N = 60 | 0.050, 0.065; 0.010 | 0.043, 0.048; 0.010 |
  | φ³, N = 100 | 0.040, 0.050; 0.008 | 0.029, 0.034; 0.009 |

  Most of the gain comes from the corrected local distances. With them, accurate wall
  distances improve the φ⁴ boundary; for φ³ the extrapolated radius still fits best
  (step 3 of φ³ above). A second seed at N = 60 gives the same picture. The disk got
  slightly worse with φ⁴ at N = 100 (0.013 → 0.018) and with φ³ at N = 60 (0.025 → 0.032);
  the kite with φ⁴ at N = 60 stays poor (0.26).

The result is shown in two ways:

- **On the original** (dashed amber curve, with optional points and inscribed disks, in 2D
  and 3D). For this comparison only, the reconstructed curve is moved onto the original by
  the rigid motion (reflections allowed) that fits best, found by iterative closest points;
  the panel reports λ̂, the Hausdorff and mean distances between the curves and the area
  ratio.
- **In its own chart** (inset, bottom right): the reconstruction exactly as the data give it,
  with a scale bar, since the chart is metric but its position, rotation and handedness are
  arbitrary. **Move it into place** places this chart beside the original and animates
  the reflection (if one is needed), rotation and translation that carry it onto the
  original.

Accuracy with φ⁴ (6000-node mesh, λ = 2.5, seed 0; distances as fractions of the
diameter; time for the reconstruction without the uncertainty estimate, native Python):

| shape | N | λ̂ | Hausdorff | mean distance | time (s) |
|---|---|---|---|---|---|
| L | 60 | 2.4973 | 0.052 | 0.011 | 1.5 |
| L | 100 | 2.4906 | 0.034 | 0.007 | 12 |
| rectangle 2 × 1 | 60 | 2.4775 | 0.038 | 0.009 | 1.5 |
| rectangle 2 × 1 | 100 | 2.4921 | 0.028 | 0.009 | 9 |
| kite | 60 | 2.4883 | 0.259 | 0.036 | 1.7 |
| kite | 100 | 2.4947 | 0.068 | 0.014 | 8 |
| star | 60 | 2.4951 | 0.097 | 0.022 | 1.8 |
| star | 100 | 2.5028 | 0.073 | 0.013 | 9 |
| annulus 0.45 < r < 1 | 100 | 2.4924 | 0.032 | 0.023 | 17 |

The error is set by the resolution: edges are found to within about one per cent of the
diameter, while corners are rounded at the scale of the wavelength (the Hausdorff distance
is attained at the sharpest corner or spike) and features narrower than it are lost; a large
drum needs more modes for the same detail, since the wavelength grows with its size; parts joined
only by such a neck are reported as separate pieces. It decreases as N grows. Times are for
the reconstruction alone (not for building Λ), native Python on two cores; memory grows like
N⁴/4 (N = 100 stores 25 million entries).

**Thin parts are a limit.** A drum made of strips about one to one and a half wavelengths
wide (for example a "Z" of two long wedges on a narrow body) is not reconstructed: the
states form strips two rows wide, the bending of such a strip is fixed only by the distances
across it, and their errors (5 to 10 %) accumulate along it, so configurations with the
strips bent or folded fit the distances as well as the true one. In tests, 2 % errors
would be needed. The bootstrap above detects this and the panel says so; more modes help
only once the strips are several points wide.

### Speed

Almost all the time goes into two dense matrix computations: building Λ (the pair matrix
Zᵀ Z, about n·N⁴/8 multiply-adds for n mesh nodes) and the tensor power iteration of step 2
(products with a rank-~4N factor of Λ). Both run in BLAS, so writing them in C++ would not
make them faster natively. In the browser, however, Pyodide's numpy has no BLAS: its matrix
product runs at ~0.5 GFLOP/s, against ~4 GFLOP/s for the OpenBLAS inside Pyodide's scipy.
The code therefore calls `scipy.linalg.blas` directly (`dsyrk` for Λ, `dgemm` elsewhere)
and uses scipy's LAPACK instead of `numpy.linalg`. With the Newton finish of step 2 (about
3× fewer iterations) and a single-pass Nyström factor of Λ, the reconstruction of the
6-gon above takes, in a Chromium browser on an 8-thread Windows PC:

| | N = 60, before | N = 60, now | N = 100, now |
|---|---|---|---|
| modes | 1.7 s | 1.2 s | 2.8 s |
| Λ | 141 s | 3.2 s | 43 s |
| reconstruction | 63 s | 4.3 s | 48 s |
| comparison with the original | 3.0 s | 1.0 s | 0.9 s |

The browser runs on one core; native Python uses all of them.

## Best-fit polygon (`polyfit.py`)

After a reconstruction, **Fit polygon** (step 3, Advanced) adds a second, separate result: the polygon that best
fits the same data, drawn as a dotted teal outline with hollow vertices (on the original and in
the inset). It *assumes* the drum is a polygon; the extra precision comes from that assumption,
not from the data alone, and the fit tests it.

- Candidate polygons are solved with the same finite-element model as `solver.py`, and their
  vertices are adjusted until the candidate's eigenvalues match ω₁ … ω_N (Levenberg–Marquardt,
  lowest eigenvalues first). The Jacobian is exact for the discrete problem and needs no extra
  solves: dω_n = u_nᵀ(dK − ω_n dM)u_n, with the mesh carried along by the vertices (nodes on an
  edge keep their fraction along it, the others move with mean value coordinates). This is the
  scheme of Aasen, Bhamre and Kempf, "Shape from sound" (arXiv:1212.5297), with the vertex added.
- The starting polygon is fitted to the reconstructed curve (Douglas–Peucker, then straight lines
  through each edge's points, intersected), so the vertex Λ is what places the fit in the right
  basin. The fitted polygon is then checked against the entries Λ_nnmm = λ∫u_n²u_m² (simple
  eigenvalues, where they do not depend on the eigenbasis), which a different polygon with the
  same eigenvalues would not reproduce; the coupling is fitted along the way.
- **Number of vertices.** "From the data": each candidate count is fitted to the lowest 30
  eigenvalues and checked against Λ_nnmm (n, m < 12). It is consistent with the data if both
  mismatches are within twice the accuracy of the model, measured as the change of the same
  quantities when the mesh is refined from n to 3n nodes; smaller mismatches carry no
  information. The count is the smallest consistent one, searched from the count suggested by
  the curve; vertices left at a straight angle are dropped. A count can also be fixed, as an
  explicit assumption.
- **Verdict.** The panel shows both mismatches next to the model accuracy and says whether a
  polygon consistent with the data was found. A drum that is not a polygon is reported as such:
  an ellipse, for instance, matches the eigenvalues as a 9-gon but misses Λ_nnmm by 2.6 % against
  an accuracy of 0.8 %. The fit is local, so "not found" can also mean that the reconstruction
  was too coarse to start it: a pentagon with two thin wedges and a notch is found at N = 60 and
  80 (vertices within 6·10⁻⁵ of the diameter) but not at N = 40, where the reconstruction misses
  the wedges. The search gives up after three vertex counts without improvement.
- Only (ω, Λ_nnmm), the coupling estimate and the reconstructed curve are used; the original
  polygon only for the comparison afterwards (the fitted polygon is placed on it by its own best
  rigid motion, refined with 2000 points per curve).

Accuracy (data from the app's own solver, N = 60–100; distances as fractions of the diameter):

| drum | reconstruction (Hausdorff) | vertices found | fitted polygon: max vertex error | time (s) |
|---|---|---|---|---|
| 6-gon with a spike, N = 60 | 0.119 | 6 | 0.0001 | 23 |
| same, N = 100 | 0.094 | 6 | 0.0000 | 56 |
| L, N = 60 | 0.070 | 6 | 0.0008 | 48 |
| triangle, N = 80 | 0.098 | 3 | 0.0000 | 25 |
| kite, N = 80 | 0.151 | 5 | 0.0000 | 34 |
| star (10 vertices), N = 80 | 0.099 | 10 | 0.0001 | 87 |
| rectangle 2 × 1, N = 80 | 0.052 | 4 | 0.0005 | 39 |

These numbers flatter the method: the data and the fit come from the same finite-element model at
the same mesh density, so their discretisation errors largely cancel (an "inverse crime"). With
data from a 24,000-node mesh, closer to the true drum, the 6-gon's vertices come out within 0.0023
of the diameter with the usual 4000-node fit, and within 0.0005 with a 12,000-node fit: the
attainable accuracy is how well the fitting model reproduces the true drum's data. Times are for
native Python on two cores; in the browser expect a few minutes (about 100 s for a pentagon at N = 60).

## Numerics (`solver.py`)

- Problem: −Δu = ω u in Ω, u = 0 on ∂Ω, with ∫_Ω u_m u_n dx = δ_mn (the sign of each u_n
  is fixed so that its largest value is positive).
- Mesh: boundary nodes spaced ≈ h on every edge, a hexagonal lattice inside, scipy
  Delaunay triangulation, removal of triangles outside the polygon, a few rounds of
  Laplacian smoothing. h is chosen from the requested number of nodes.
- Curved drums and holes arrive as closed polylines (outer boundary first, then the
  holes; the page sends about 1500 points per loop) with a corner flag per point.
  - Each stretch between corners is resampled at spacing ≈ h along the curve, with a
    node exactly at every corner.
  - The inside and distance tests use a k-d tree and horizontal bands. They give exactly
    the same answers as testing every edge.
  - A polygon is meshed exactly as before.
  - Checks: unit disk, ~16k nodes: ω₁ = 5.7836 (exact j₀,₁² = 5.7832). Annulus
    0.5 < r < 1: ω₁ within 4·10⁻⁴. Half disk: ω₁ within 2·10⁻⁴.
- Discretisation: piecewise-linear (P1) finite elements. The generalised eigenproblem
  K u = ω M u on the interior nodes is solved by shift-invert Lanczos: ARPACK
  (`scipy.sparse.linalg.eigsh`) when available, otherwise a built-in Lanczos iteration
  with full reorthogonalisation that needs only numpy and SuperLU (it agrees with ARPACK
  to ~1e-15). The panel reports which one ran.
- Accuracy: P1 eigenvalues converge from above at rate O(h²), more slowly near
  re-entrant corners. Unit square, ~10k nodes: ω₁ = 19.742 (exact 2π² = 19.739).
  L-shape [−1,1]² minus a quadrant, ~4k nodes: ω₁ = 9.663 (reference 9.6397).

`python solver.py` runs these checks and two reconstructions of the L-shape. The solver can be used on its own:

```python
from solver import dirichlet_modes
r = dirichlet_modes([[0, 0], [1, 0], [1, 1], [0, 1]], n_modes=20, target_nodes=8000)
r["eigenvalues"], r["modes"], r["nodes"], r["triangles"]

# a curved drum with a hole: closed polylines, outer first, and a corner flag per point
import numpy as np
t = 2 * np.pi * np.arange(1024) / 1024
circle = lambda r: np.column_stack([r * np.cos(t), r * np.sin(t)]).tolist()
r = dirichlet_modes({"loops": [circle(1.0), circle(0.5)], "corners": [[0] * 1024] * 2}, 20, 8000)
```

## Files

```
index.html, style.css     page
solver.py                 drum checks (polygons, curves, holes), mesher, P1 FEM, eigensolvers, vertex tensor, JSON interface
reconstruct.py            reconstruction from (omega, Lambda) only; comparison with the original
polyfit.py                best-fit polygon to the same data (assumes a polygon; tests the assumption)
serve.py                  optional local server (native Python), serves this folder
js/main.js                UI state, mode list, animation loop
js/engine.js              chooses the local server or the in-browser engine
js/dynamics.js            phi^3 / phi^4 evolution in the mode basis
js/audio.js               the sound of the drum (one tone per mode, Web Audio)
js/pyodide-worker.js      runs solver.py under Pyodide in a Web Worker
js/view2d.js              2D plane: grid, pan/zoom, polygon editor, level curves
js/freeform.js            freeform drums: the curve through handles, validity, mouse editing
js/formula.js             formula drums: parser, sampling of r = f(x), the graph view
js/view3d.js              3D view (three.js)
js/field.js               colour map, rasterisation, marching-triangle contours
js/geometry.js            simple-polygon tests, vertex insertion
vendor/                   three.js r160 (MIT licence)
```

The repository root contains an empty `.nojekyll` file so that GitHub Pages serves these
files as they are.
