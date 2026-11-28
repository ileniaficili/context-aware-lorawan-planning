# Pseudocode of the planning pipeline

Notation follows the paper. Coordinates are metric (UTM 33N) and relative to the centre of the study disc. All parameter values are listed in [`config/parameters.yaml`](../config/parameters.yaml).

- `D`: demand points; `C`: candidate gateway sites; `w(c)`: installation cost of site `c`
- `cov(c) ⊆ D`: demand points served by candidate `c`; `E_mesh`: feasible gateway-to-gateway links
- `α`: coverage target (0.95); `d_max`: maximum device–gateway distance (900 m)

---

## Algorithm 1 – Discretization (Step 1)

```text
procedure DEMAND_GRID(buildings, R = 1000, δ = 25)
    D ← ∅
    for each point p on a square grid of step δ with |p| ≤ R do
        if p is not inside any building footprint then D ← D ∪ {p}
    return D

procedure CANDIDATES(buildings, R, A_min = 120, s_min = 80, Δh = 3)
    C ← ∅
    sort buildings by height (desc), then footprint area (desc)
    for each building b in this order do
        if area(b) < A_min or |centroid(b)| > R then continue
        if some c ∈ C lies closer than s_min to centroid(b) then continue
        C ← C ∪ {rooftop site at centroid(b), antenna height h(b) + Δh, cost w = 1.0}
    add the fixed sites of parameters.yaml (municipal site with w = 0.1, ...)
    return C
```

## Algorithm 2 – Baseline path loss (Step 2.1)

```text
function L_BASE(model, d, f, h_tx, h_rx)
    if model = Okumura–Hata:   return Eq. (11)–(14) with d ← max(d, 50 m)
    if model = COST-231 Hata:  return Eq. (15)–(17) with d ← max(d, 50 m), C_m ∈ {0, 3} dB
    if model = ITU-R P.1812:   return L_fs(d, f) + L_d(terrain profile, step 25 m)     ▷ delta-Bullington,
                                                                                         clutter height 0 m
```

## Algorithm 3 – Building NLoS penalty (Step 2.2)

```text
function ΔL_NLOS(link tx → rx, buildings)
    B ← buildings whose footprint intersects the 2-D segment tx–rx
    if B = ∅ then return 0
    for each b_i ∈ B: d_i ← distance of the intersection from tx; h_i ← height(b_i); δ_i ← chord length in b_i

    L_diff ← DEYGOUT({(d_i, h_i)}, 0, h_tx, |rx − tx|, h_rx)          ▷ Path A, Eq. (21)–(24)
    L_pen  ← Σ_i (2·L_wall + α_wall·δ_i)                               ▷ Path B, Eq. (25)
    return clamp(min(L_diff, L_pen), 0, 40 dB)                         ▷ Eq. (20), capped at 40 dB

function DEYGOUT(obstacles, d_s, h_s, d_e, h_e)
    S ← obstacles with d_s < d_i < d_e
    if S = ∅ then return 0
    for each i ∈ S: v_i ← Fresnel parameter of obstacle i w.r.t. the chord (d_s, h_s)–(d_e, h_e)
    i* ← argmax_i v_i
    if J(v_i*) ≤ 0 then return 0                                        ▷ J(v) = 0 for v ≤ −0.78
    return J(v_i*) + DEYGOUT(obstacles, d_s, h_s, d_i*, h_i*) + DEYGOUT(obstacles, d_i*, h_i*, d_e, h_e)
```

## Algorithm 4 – Terrain penalty and link quality (Steps 2.3–2.5)

```text
function ΔL_TERRAIN(link, DTM)                                         ▷ Hata baselines only
    sample the DTM along the link every 25 m; antenna heights are added to ground elevation
    reduce the profile to Bullington's single equivalent knife-edge, compute v
    return clamp(J(v), 0, 30 dB)

function LINK(device p, site c, scenario)
    L ← L_BASE + ΔL_NLOS + ΔL_TERRAIN                                   ▷ Eq. (7); ΔL_TERRAIN = 0 for P.1812
    RSSI ← P_tx,ED + G_ED + G_GW − L
    SNR  ← RSSI − N,  N = −174 + 10·log10(125 kHz) + 6 dB
    SF   ← smallest SF ∈ {7..12} with RSSI ≥ γ_th(SF) and SNR ≥ SNR_th(SF)   ▷ Table 5; undefined if none
    return (RSSI, SNR, SF)
```

## Algorithm 5 – Spatial graph (Step 3)

```text
procedure BUILD_GRAPH(D, C, scenario, SF_max = 12)
    E_cov ← ∅;  E_mesh ← ∅
    for each p ∈ D, c ∈ C with |p − c| ≤ d_max do
        (RSSI, SNR, SF) ← LINK(p, c, scenario)
        if SF is defined and SF ≤ SF_max then E_cov ← E_cov ∪ {(p, c, SF)}
    for each pair c_a, c_b ∈ C with |c_a − c_b| ≤ 3000 m do
        compute RSSI with gateway power 27 dBm, gateway gains at both ends, same loss terms
        if RSSI ≥ −125 dBm then E_mesh ← E_mesh ∪ {(c_a, c_b)}
    return G = (D ∪ C, E_cov ∪ E_mesh)
```

## Algorithm 6 – Greedy–Repair–Prune (Step 4)

```text
procedure GREEDY(G, α)
    X ← ∅;  covered ← ∅
    while |covered| < ⌈α·|D|⌉ do
        c* ← argmax_{c ∉ X} |cov(c) \ covered| / w(c)     ▷ candidates scanned in list order; ties keep the first,
                                                           except that a tie with the municipal site selects it
        if the gain of c* is 0 then break
        X ← X ∪ {c*};  covered ← covered ∪ cov(c*)
    return X

procedure REPAIR(G, X)
    loop
        K ← connected components of the mesh graph induced by X
        if |K| ≤ 1 then return X
        for each c ∉ X: b(c) ← number of components in K containing a mesh neighbour of c
        c* ← argmax_c (b(c) − 1), ties broken by the lowest w(c)
        if b(c*) − 1 ≤ 0 then return X                     ▷ connectivity cannot be restored
        X ← X ∪ {c*}

procedure PRUNE(G, X, α)
    repeat
        for each x ∈ X (the municipal site tried last) do
            if coverage(X \ {x}) ≥ α and the mesh of X \ {x} is connected then
                X ← X \ {x};  restart the scan
    until no gateway can be removed
    return X

GRP(G, α) = PRUNE(G, REPAIR(G, GREEDY(G, α)), α)
```

## Algorithm 7 – SF trade-off and exact minimum (Sec. 5.2, Table 7)

```text
X_ref ← GRP(BUILD_GRAPH(D, C, scenario, SF_max = 12), α)              ▷ gateway set of Table 6
for SF = 7 .. 12 do
    G_SF ← graph keeping only coverage edges with minimum feasible SF ≤ SF
    report coverage(X_ref on G_SF)                                     ▷ "Fixed set"
    report |GRP(G_SF, α)| and its coverage                             ▷ k_GRP
    k* ← smallest k such that some subset X ⊆ C, |X| = k, has coverage ≥ α on G_SF and a connected mesh
         (exhaustive enumeration of all subsets of size 1, 2, 3, ...)
    report k* and the coverage of its minimum-cost subset
```

## Algorithm 8 – Optimality benchmark (Sec. 5.x, R1.8)

```text
for each scenario and each SF = 7 .. 12 do
    X_GRP ← GRP(G_SF, α);  record cost, coverage, run time
    X_opt ← argmin { Σ_{c∈X} w(c) : |X| ≤ 3, coverage(X) ≥ α, mesh(X) connected }   ▷ 147,536 subsets
    record cost, coverage, run time;  gap ← (cost(X_GRP) − cost(X_opt)) / cost(X_opt)
    ▷ |X| ≤ 3 is sufficient: only the municipal site has w < 1, so any 4-site subset costs ≥ 3.1,
    ▷ while a feasible subset with cost ≤ 3.0 exists in every case
    repeat 100 times: permute the candidate list at random, run GRP, record k, cost and sites
```

## Algorithm 9 – Sensitivity to wall-penetration parameters (R1.6)

```text
for L_wall ∈ {3.5, 7, 10.5, 14} dB, α_wall ∈ {0.075, 0.15, 0.3, 0.6} dB/m do
    rebuild G for scenarios A and D
    report: coverage of X_ref (all SFs and SF7), mean best-server path loss of X_ref,
            GRP solution, share of obstructed links where L_pen < L_diff
```

## Algorithm 10 – Building-height uncertainty (R1.7)

```text
for r = 1 .. N (N = 50 for scenario A, 10 for scenario D), plus "all lower" and "all upper" bounds do
    for each building:
        EUBUCCO height with confidence interval [lo, up]  → h ~ U(lo, up)
        EUBUCCO height without interval                   → h ← h·U(1 − 0.224, 1 + 0.224)
        height from building:levels                       → h ← levels · U(2.7, 3.5)
        fallback (sample median)                          → h ~ U(Q1, Q3) of the known heights
        OSM height tag                                    → unchanged
    regenerate candidates (antenna heights follow the roofs), rebuild G, run GRP
    report: coverage and mean path loss of X_ref, GRP size, cost, coverage and sites
```
