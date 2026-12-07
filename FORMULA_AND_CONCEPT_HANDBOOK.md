# Formula & concept handbook — MPPGCL JE Mechanical

**Use note:** relations are standard core equations, with assumptions/sign conventions noted in each card. Verify constants, diagram conventions and official exam scope against current notification and prescribed diploma texts.

## U1 — Engineering Mechanics & Strength of Materials
### Force systems and equilibrium
- Definition: बलों का समूह किसी body पर resultant और moment बनाता है; static equilibrium में ΣFx=0, ΣFy=0, ΣM=0.
- Formula/key: `ΣF=0; ΣM=0`
- Diagram: Free-body diagram: body isolate, all external forces/reactions, axes, resolve components.

### Friction laws
- Definition: घर्षण संपर्क सतहों की relative motion/प्रवृत्ति का विरोध करता है। limiting friction normal reaction के अनुपाती होता है।
- Formula/key: `Fmax=μN; tanφ=μ`
- Diagram: Block on rough plane; N perpendicular, friction tangent and opposing impending motion.

### Centroid and centre of gravity
- Definition: Centroid क्षेत्र का geometrical centre; centre of gravity वह बिंदु जहाँ वजन का resultant माना जाता है।
- Formula/key: `x̄=ΣAi xi/ΣAi; ȳ=ΣAi yi/ΣAi`
- Diagram: Composite area: reference axes, signed areas, holes negative.

### Area moment of inertia
- Definition: Area moment of inertia axis के सापेक्ष area distribution बताता है; bending stiffness में उपयोग।
- Formula/key: `I=∫y²dA; parallel-axis I=IG+Ad²`
- Diagram: Show rectangle about centroidal and base axes; mark d.

### Simple lifting machines
- Definition: Machine effort को load से जोड़ती; MA, VR और efficiency मुख्य performance metrics हैं।
- Formula/key: `MA=W/P; VR=distance effort/distance load; η=MA/VR×100%`
- Diagram: Lever/pulley diagram; effort and load travel arrows.

### Stress, strain and Hooke law
- Definition: Stress = internal force/area; strain = deformation/original dimension; elastic range में stress strain के proportional.
- Formula/key: `σ=P/A; ε=δ/L; σ=Eε`
- Diagram: Axial bar with P, L, δ and area A.

### Ductile/brittle stress-strain curves
- Definition: Ductile material yield और substantial plastic deformation दिखाता; brittle में fracture तक plastic region छोटा।
- Formula/key: `E=slope initial elastic region; resilience area elastic region`
- Diagram: Stress-strain axes; proportional limit, yield, UTS, fracture.

### Elastic constants and Poisson ratio
- Definition: E, G, K elastic moduli; Poisson ratio lateral strain/longitudinal strain का negative ratio.
- Formula/key: `E=2G(1+ν)=3K(1−2ν); E=9KG/(3K+G)`
- Diagram: Cube under axial load; longitudinal and lateral strains.

### Thermal stress
- Definition: Expansion/contraction रोकने पर temperature change से stress विकसित होता है।
- Formula/key: `Free expansion δ=αLΔT; fully restrained σ=EαΔT`
- Diagram: Bar between rigid supports, ΔT arrow, reactions.

### SFD/BMD and beams
- Definition: Shear-force diagram और bending-moment diagram beam में internal V और M की variation दिखाते हैं।
- Formula/key: `dM/dx=V; dV/dx=−w (sign convention dependent)`
- Diagram: Cantilever, simply supported, overhang; load/reaction and sign axes.

### Bending equation and shear stress
- Definition: Elastic pure bending में stress neutral axis से दूरी के साथ linear बदलता है।
- Formula/key: `M/I=σ/y=E/R; τ=VQ/(Ib)`
- Diagram: Beam cross-section, neutral axis, stress distribution.

### Torsion of circular shafts
- Definition: Circular shaft torque से shear stress और angular twist अनुभव करता है।
- Formula/key: `T/J=τ/r=Gθ/L; solid J=πd⁴/32`
- Diagram: Shaft with torque arrows, radius, twist angle.

### Thin cylinders and spheres
- Definition: Thin-wall vessel में membrane stresses pressure को resist करते हैं।
- Formula/key: `Cylinder σhoop=pd/2t; σlong=pd/4t; sphere σ=pd/4t`
- Diagram: Cut cylinder and sphere with pressure arrows.

### Helical and leaf springs
- Definition: Spring elastic energy store करती है; helical spring load पर shear-dominated deformation दिखाता है।
- Formula/key: `For close-coiled ideal spring δ=8WD³n/(Gd⁴); k=W/δ`
- Diagram: Helical spring and leaf stack; load and deflection.

### Columns and struts
- Definition: Slender compression member buckling से fail हो सकता है; end conditions effective length बदलती हैं।
- Formula/key: `Euler Pcr=π²EI/(Le)²; Rankine combines crushing and buckling`
- Diagram: Pinned column; effective length cases.

### Principal stresses and Mohr circle
- Definition: Principal planes पर shear stress zero; Mohr circle stress transformation का graphical tool है।
- Formula/key: `σ1,2=(σx+σy)/2 ± √[((σx−σy)/2)²+τxy²]; τmax=radius`
- Diagram: Mohr circle center C, radius R, axes σ/τ, angle 2θ.

## U2 — Theory of Machines & Machine Design
### Links, pairs, chains and mobility
- Definition: Kinematic link motion transmit करता; pair relative constrained motion; chain links का connected arrangement.
- Formula/key: `Planar mobility often F=3(n−1)−2j1−j2`
- Diagram: Four-link sketch; label links, joints and fixed link.

### Kutzbach criterion
- Definition: Mechanism mobility constraints से degrees of freedom अनुमानित करता है।
- Formula/key: `F=3(n−1)−2J1−J2 (planar)`
- Diagram: Link/joint count callout; warn special geometry.

### Four-bar and slider-crank inversions
- Definition: Same chain में अलग link fixed करने से अलग inversions/mechanisms मिलते हैं।
- Formula/key: `Slider-crank ideal displacement relation x≈r cosθ + √(l²−r²sin²θ)`
- Diagram: Four-bar and slider-crank labeled schematic.

### Quick-return, Oldham, Scotch-yoke
- Definition: Quick-return gives unequal forward/return time; Oldham connects parallel offset shafts; Scotch yoke converts rotation/translation.
- Formula/key: `Quick-return time ratio depends on crank angle geometry`
- Diagram: Animated crank, slotted yoke and offset discs.

### Velocity and acceleration analysis
- Definition: Mechanism points’ velocity/acceleration from relative motion and instantaneous centre/vector methods.
- Formula/key: `v=ωr; a_t=αr; a_n=ω²r`
- Diagram: Crank and connecting rod with velocity vectors.

### Cams and followers
- Definition: Cam profile follower को prescribed displacement देता है; rise/dwell/return segments.
- Formula/key: `Follower motion laws: SHM/cycloidal/uniform velocity; choose based on shock`
- Diagram: Cam with base circle, lift, dwell, follower.

### Gear terminology and tooth profiles
- Definition: Gears transmit motion via teeth; involute common profile, cycloidal used in specific systems.
- Formula/key: `Gear ratio ω1/ω2= z2/z1 (external gears opposite direction)`
- Diagram: Pitch circles, module, addendum, dedendum, pressure angle.

### Interference, undercutting, gear trains
- Definition: Interference occurs non-conjugate contact; undercut weakens tooth; train sets speed/torque ratio.
- Formula/key: `Simple train ratio from tooth counts; compound ratios multiply`
- Diagram: Two-stage compound train with labels.

### Flywheel
- Definition: Flywheel cyclic energy fluctuation smooth करता; speed variation घटाता, mean power नहीं बढ़ाता।
- Formula/key: `ΔE=Iω²Cs (approx); Cs=(ωmax−ωmin)/ωmean`
- Diagram: Flywheel with energy fluctuation graph.

### Governors Watt/Porter/Proell/Hartnell
- Definition: Governor mean speed के आसपास load variation पर fuel/steam supply regulate करता।
- Formula/key: `Height h≈g/ω² for ideal Watt governor`
- Diagram: Centrifugal balls, sleeve, spring-loaded governor.

### Balancing
- Definition: Rotating/reciprocating masses की unbalanced forces/couples reduce करना vibration घटाता।
- Formula/key: `Rotating unbalance force F=mrω²`
- Diagram: Rotor with mass vectors and correction plane.

### Free, damped, forced vibration and whirling
- Definition: Free response natural frequency; damping dissipates energy; forced response excitation; critical speed resonance.
- Formula/key: `ωn=√(k/m); ζ=c/(2√km); resonance near excitation=natural`
- Diagram: Amplitude vs frequency resonance curve and shaft critical speed.

### Design factors, endurance, Soderberg/Goodman
- Definition: Fatigue design fluctuating stress, endurance strength, safety factor and mean stress considers.
- Formula/key: `Goodman: σa/Se+σm/Sut=1/n; Soderberg uses Sy in mean-stress intercept`
- Diagram: σm-σa diagram with Goodman/Soderberg lines.

### Riveted, welded and bolted joints
- Definition: Joints transfer load; select by loading, fabrication, inspection and failure modes.
- Formula/key: `Bolt tensile stress=F/At; weld throat area=0.707sL for 45° fillet ideal`
- Diagram: Lap joint, butt joint, fillet weld and bolt preload.

### Shafts, keys, couplings
- Definition: Shaft transmits torque/bending; key prevents relative rotation; coupling connects shafts.
- Formula/key: `Combined shaft design uses torsion/bending equivalent moments`
- Diagram: Shaft-key-coupling exploded diagram.

### Clutches, brakes and dynamometers
- Definition: Clutch engages power; brake dissipates energy; dynamometer measures torque/power.
- Formula/key: `P=Tω; uniform pressure/wear assumptions change clutch torque formula`
- Diagram: Multi-plate clutch and brake drum, torque arm.

### Belt/rope/chain drives
- Definition: Flexible drives transmit power; slip/creep in belt, positive engagement chain.
- Formula/key: `Flat belt T1/T2=e^(μθ); P=(T1−T2)v`
- Diagram: Pulley belt wrap angle and tight/slack sides.

### Rolling contact and hydrodynamic bearings
- Definition: Rolling bearings use rolling elements; hydrodynamic journal bearing develops fluid film by wedge action.
- Formula/key: `Bearing life L10=(C/P)^p million revolutions; p=3 balls, 10/3 rollers`
- Diagram: Journal, oil wedge, rolling-element bearing cutaway.

### Power screws and self-locking
- Definition: Screw converts rotation to axial motion; self-locking prevents load back-driving.
- Formula/key: `Lead angle λ; friction angle φ=tan⁻¹μ; self-locking when φ>λ (ideal)`
- Diagram: Screw jack with lead, mean diameter, load.

## U3 — Thermodynamics
### Systems, properties, state and processes
- Definition: Closed system mass fixed; open control volume mass crosses; isolated exchanges neither. Intensive independent of mass; extensive scales with mass.
- Formula/key: `Specific property=extensive/mass; state postulate for simple compressible system`
- Diagram: Boundary/control volume sketch with mass and heat/work arrows.

### Zeroth and first laws
- Definition: Zeroth law establishes temperature equilibrium; first law energy conservation.
- Formula/key: `Q−W=ΔU (closed system, sign convention); SFEE for steady flow`
- Diagram: Thermometer contact and piston-cylinder energy balance.

### Joule, internal energy, enthalpy and SFEE
- Definition: U microscopic energy; H=U+pV; steady-flow energy balances heat/work/enthalpy/kinetic/potential.
- Formula/key: `h=u+pv; q−w_s=Δh+Δ(V²/2)+gΔz`
- Diagram: Turbine/compressor control volume.

### Second law and Carnot
- Definition: Second law sets direction/limits; Carnot engine between reservoirs has maximum reversible efficiency.
- Formula/key: `ηCarnot=1−TL/TH (K); COPR=TL/(TH−TL)`
- Diagram: Carnot cycle T-s diagram with two isotherms/two adiabats.

### Entropy and Clausius inequality
- Definition: Entropy is property; isolated system entropy does not decrease; irreversibility generates entropy.
- Formula/key: `dS≥δQ/T; ΔS_universe≥0; reversible equality`
- Diagram: T-s area and entropy generation block.

### Availability/exergy
- Definition: Exergy is maximum useful work relative to environment; irreversibility destroys exergy.
- Formula/key: `Exergy destruction=T0 Sgen`
- Diagram: Plant process with dead-state/environment reference.

### Steam tables, Mollier chart, dryness fraction
- Definition: Steam states determined from pressure/temperature or quality in two-phase region; h-s chart visualizes processes.
- Formula/key: `x=(mg)/(mf+mg); wet steam h=hf+xhfg`
- Diagram: T-v dome, triple point, Mollier h-s axes.

### Ideal/real gases and air-standard cycles
- Definition: Ideal gas approximates pv=RT; air-standard cycles compare Otto/Diesel/Dual/Brayton and Stirling/Ericsson.
- Formula/key: `Otto η=1−1/r^(γ−1); Diesel η=1−[1/r^(γ−1)]·[(ρ^γ−1)/(γ(ρ−1))]`
- Diagram: P-v diagrams for Otto/Diesel/Brayton.

### Cycle efficiencies and comparisons
- Definition: Cycle efficiency depends on heat addition/rejection and process assumptions; real engine losses lower output.
- Formula/key: `ηth=Wnet/Qin; Brayton ideal η=1−1/rp^((γ−1)/γ)`
- Diagram: Cycle comparison chart; assumptions explicitly stated.

## U4 — Power Plant Engineering
### Thermal plant layout and Rankine cycle
- Definition: Boiler, turbine, condenser, pump form basic steam power loop; Rankine is vapor power cycle.
- Formula/key: `ηRankine=Wnet/Qin; pump work≈vΔp`
- Diagram: Boiler→turbine→condenser→pump loop, flow arrows.

### Reheat, regeneration and binary cycles
- Definition: Reheat raises steam quality at turbine exit; regeneration feedwater heating improves cycle efficiency; binary uses fluids suited to temperature range.
- Formula/key: `Cycle efficiency net work/heat input; state enthalpy differences`
- Diagram: Rankine T-s diagrams with reheat/feedwater heater.

### Boiler types and named boilers
- Definition: Fire-tube gases inside tubes; water-tube water inside tubes; high-pressure designs circulate/evaporate differently.
- Formula/key: `Boiler efficiency=useful heat absorbed/fuel heat supplied`
- Diagram: Cochran/Lancashire fire-tube vs Babcock-Wilcox water-tube cross-section.

### Mountings, accessories, draft and efficiency
- Definition: Mountings are safety/operation essentials; accessories improve performance; draft drives flue gas flow.
- Formula/key: `Boiler efficiency by direct/indirect method; draft pressure difference`
- Diagram: Safety valve, water-level indicator, economizer, air preheater, chimney.

### Nozzles and critical flow
- Definition: Nozzle converts enthalpy into kinetic energy; convergent-divergent nozzle can accelerate supersonic flow after throat.
- Formula/key: `V²/2≈Δh; critical pressure ratio depends on γ and flow model`
- Diagram: C-D nozzle throat and pressure profile.

### Impulse/reaction turbines and compounding
- Definition: Impulse pressure drop mainly nozzle; reaction pressure drop across moving and fixed blades; compounding controls rotor speed.
- Formula/key: `Blade velocity triangles; degree reaction=rotor enthalpy drop/total stage drop`
- Diagram: De Laval/Curtis/Parsons stage with velocity triangles.

### Condensers, vacuum and cooling towers
- Definition: Condenser rejects exhaust heat and maintains low back pressure; cooling tower transfers heat to atmosphere.
- Formula/key: `Condenser efficiency/ vacuum metrics depend definitions; identify adopted formula`
- Diagram: Surface vs jet condenser; cooling tower water/air paths.

### Coal/ash, pulverized firing and ESP
- Definition: Fuel preparation improves combustion; ash handling removes residue; ESP electrostatically captures particulates.
- Formula/key: `Combustion efficiency and particulate collection efficiency`
- Diagram: Coal mill, furnace, ESP plates, hopper and stack.

### Hydro, diesel and gas turbine plants
- Definition: Hydro uses potential/kinetic water energy; diesel reciprocating; gas turbine Brayton cycle.
- Formula/key: `Hydro P=ρgQHη; GT ideal Brayton relation`
- Diagram: Three compact plant layouts.

### Nuclear reactors and plant economics
- Definition: Moderator slows neutrons; coolant removes heat; control rods absorb neutrons. Plant factors quantify utilization and tariff.
- Formula/key: `Capacity factor=actual energy/(rated capacity×time); load factor=average/max demand`
- Diagram: PWR/BWR schematic; reactor core labels.

## U5 — IC Engines, RAC & Heat Transfer
### 2/4-stroke SI/CI engines
- Definition: SI spark ignites premixed charge; CI compression raises air temperature and fuel self-ignites; four-stroke has intake/compression/power/exhaust.
- Formula/key: `Ideal Otto/Diesel cycle formulas; indicated vs brake power`
- Diagram: P-v diagrams and four stroke sequence.

### Fuel supply, ignition, cooling and lubrication
- Definition: Carburetion/MPFI and injection meter fuel; ignition system sparks SI; cooling/lubrication control thermal/friction conditions.
- Formula/key: `Fuel-air ratio; BSFC=ṁfuel/BP`
- Diagram: Fuel path and lubrication/cooling loops.

### Combustion, knocking, octane/cetane
- Definition: Knock is abnormal combustion; octane rates SI anti-knock; cetane indicates CI ignition quality.
- Formula/key: `IP=IMEP×swept volume×power cycles (appropriate engine); BP=2πNT/60`
- Diagram: SI end-gas knock vs CI ignition delay.

### Engine tests and heat balance
- Definition: IP from cylinder work; BP measured shaft; FP=IP−BP; Morse test estimates cylinder contribution.
- Formula/key: `ηm=BP/IP; heat balance input=work+coolant+exhaust+unaccounted`
- Diagram: Dynamometer and heat balance Sankey.

### Supercharging and emissions
- Definition: Supercharging increases intake density; emissions controls reduce pollutants with tradeoffs.
- Formula/key: `Air mass flow and power rise depend charge density and constraints`
- Diagram: Turbocharger exhaust turbine/compressor and after-treatment.

### Air refrigeration and VCRS/VARS
- Definition: Bell-Coleman uses air cycle; VCRS compresses refrigerant; absorption uses heat-driven solution cycle.
- Formula/key: `COPR=Q_L/W; VCRS states compressor, condenser, expansion, evaporator`
- Diagram: VCRS p-h diagram and Bell-Coleman schematic.

### Refrigerants ODP/GWP and psychrometry
- Definition: Refrigerant selection considers safety, performance, ODP/GWP; psychrometry describes moist air.
- Formula/key: `RH=pv/ps; humidity ratio ω=0.622pv/(p−pv); COP=QL/W`
- Diagram: Psychrometric chart: DBT, WBT, DPT, RH and process lines.

### Conduction and insulation
- Definition: Conduction heat transfer due temperature gradient; composite layers add thermal resistance.
- Formula/key: `Q̇=kAΔT/L; Rcond=L/kA; cylindrical critical radius rcr=k/h`
- Diagram: Wall layers and insulation cylinder.

### Convection and dimensionless numbers
- Definition: Convection combines fluid motion and thermal diffusion; free vs forced driven by buoyancy/external flow.
- Formula/key: `Nu=hL/k; Re=ρVL/μ; Pr=μcp/k; Gr=gβΔTL³/ν²`
- Diagram: Boundary layer and characteristic length.

### Radiation laws and black/grey bodies
- Definition: Thermal radiation electromagnetic; black body ideal absorber/emitter; grey body emissivity approximately wavelength-independent.
- Formula/key: `Q̇=εσA(T⁴−Tsurr⁴); Wien λmaxT=b`
- Diagram: Radiation exchange between surfaces.

### Heat exchangers LMTD/NTU
- Definition: Parallel/counterflow exchanger transfers heat between streams; counterflow generally larger driving force for same terminal conditions.
- Formula/key: `Q̇=UAΔTlm; ΔTlm=(ΔT1−ΔT2)/ln(ΔT1/ΔT2)`
- Diagram: Temperature profiles parallel vs counterflow.

## U6 — Fluid Mechanics & Hydraulic Machines
### Fluid properties, viscosity, surface tension, capillarity
- Definition: Density, viscosity and surface tension govern fluid response; capillarity arises surface tension and wetting.
- Formula/key: `Newton τ=μdu/dy; capillary rise h=4σcosθ/(ρgd) for tube diameter d`
- Diagram: Viscosity layers and capillary tube.

### Pascal, pressure measurement and hydrostatics
- Definition: Pressure at rest varies with depth; Pascal pressure transmitted; manometers compare pressure heads.
- Formula/key: `p=p0+ρgh; hydrostatic resultant F=ρgA h̄`
- Diagram: U-tube manometer and submerged plane.

### Buoyancy and metacentric height
- Definition: Buoyant force equals displaced-fluid weight; metacentric height indicates initial stability of floating body.
- Formula/key: `BM=Iwaterplane/Vdisplaced; GM=BM−BG`
- Diagram: Floating body B, G, M and small heel.

### Flow types, continuity and Bernoulli
- Definition: Continuity conserves mass; Bernoulli ideal along streamline under stated assumptions.
- Formula/key: `ρAV constant incompressible; p/ρg+V²/2g+z=constant`
- Diagram: Streamline between two sections with pressure/head.

### Meters, notches and weirs
- Definition: Venturi/orifice/Pitot infer flow from pressure/velocity; notches/weirs measure open-channel discharge.
- Formula/key: `Q=Cd A√(2Δp/ρ) simplified; Venturi relation uses area ratio`
- Diagram: Venturi throat, Pitot stagnation port, V-notch.

### Laminar/turbulent, pipe losses and water hammer
- Definition: Reynolds number characterizes flow regime; Darcy-Weisbach estimates friction head; sudden valve closure creates pressure wave.
- Formula/key: `Re=ρVD/μ; hf=f(L/D)V²/2g; minor loss=K V²/2g`
- Diagram: Pipe with major/minor loss and transient wave.

### Boundary layer and dimensional analysis
- Definition: Boundary layer velocity develops from no-slip; Buckingham π organizes dimensionless variables.
- Formula/key: `π groups count n−k; Reynolds/Froude/Weber etc.`
- Diagram: Flat plate boundary layer and π variable table.

### Impact of jets and turbines
- Definition: Jet momentum change creates force; hydraulic turbine extracts head to shaft work.
- Formula/key: `F=ṁ(Vin−Vout); P=ρgQHη`
- Diagram: Jet striking moving vane; velocity triangles.

### Pelton/Francis/Kaplan details
- Definition: Specific speed helps classify/compare turbines; draft tube recovers kinetic head in reaction turbine; cavitation damages.
- Formula/key: `Ns turbine convention depends units; always state definition`
- Diagram: Runner, guide vanes, draft tube, governor.

### Centrifugal/reciprocating pumps
- Definition: Centrifugal pump needs priming; reciprocating pump positive displacement; NPSH prevents cavitation.
- Formula/key: `Manometric efficiency=manometric head/impeller theoretical head; Q=area×velocity`
- Diagram: Pump head/indicator diagram and air vessel.

## U7 — Production Engineering & Material Science
### BCC/FCC/HCP crystal structures
- Definition: Crystal structures differ atomic packing and slip systems, affecting ductility and properties.
- Formula/key: `APF BCC≈0.68; FCC≈0.74; HCP≈0.74`
- Diagram: Unit cells with atoms at corners/face/body.

### Fe-Fe3C equilibrium diagram
- Definition: Diagram maps phases vs temperature/carbon under equilibrium; eutectoid/eutectic/peritectic reactions differ.
- Formula/key: `Eutectoid: γ→α+Fe3C near 0.76%C/727°C (commonly); values depend diagram convention`
- Diagram: Iron-carbon diagram annotate invariant reactions.

### Heat treatment and TTT
- Definition: Annealing softens/relieves; normalizing refines; hardening quench; temper reduces brittleness; case hardening surface.
- Formula/key: `TTT transformation time-temperature; hardness trends qualitative`
- Diagram: TTT curve nose and cooling paths.

### Steels, cast irons and nonferrous alloys
- Definition: Composition and processing tune strength, ductility, corrosion, machinability; cast iron carbon higher than steel range.
- Formula/key: `Classification by composition/microstructure; avoid single property stereotype`
- Diagram: Microstructure montage ferrite/pearlite/cementite/graphite.

### Casting patterns, moulding, gating and Chvorinov
- Definition: Pattern allowances compensate shrinkage/draft/machining; gating feeds metal; riser supplies shrinkage.
- Formula/key: `Chvorinov t_s=C(V/A)^n, n often≈2 empirically`
- Diagram: Pattern, sprue, runner, gate, riser and mould cavity.

### Special casting and defects
- Definition: Die, centrifugal and investment casting suit different geometries/materials; defects include porosity, misrun, cold shut, shrinkage.
- Formula/key: `Process selection by precision, batch, alloy, size and cost`
- Diagram: Process comparison panels and defect cross sections.

### Welding processes/flames and defects
- Definition: Arc/gas/TIG/MIG/resistance processes join by heat/pressure; brazing filler melts below base metal.
- Formula/key: `Heat input often H≈ηVI/v (unit conversion required)`
- Diagram: TIG/MIG arc, gas flame zones, weld defects.

### Metal forming operations
- Definition: Rolling reduces thickness; forging shapes compression; extrusion pushes through die; drawing pulls through die; sheet operations cut/form.
- Formula/key: `True strain ln(A0/A) or ln(t0/t) for appropriate deformation`
- Diagram: Rolling/forging/extrusion/drawing schematic.

### Cutting mechanics and Merchant circle
- Definition: Orthogonal cutting idealizes edge perpendicular to cutting velocity; Merchant circle resolves forces and shear.
- Formula/key: `Merchant relation φ≈45°+α/2−β/2 under assumptions`
- Diagram: Chip, rake angle α, shear plane φ, force components.

### Tool geometry, wear and Taylor equation
- Definition: Tool geometry influences chip/force; wear mechanisms temperature/abrasion/diffusion; life relates speed/feed/depth.
- Formula/key: `VT^n=C (Taylor; fixed conditions); extended V T^n f^m d^p=C`
- Diagram: Tool angles and flank crater wear.

### Machine tools and nontraditional machining
- Definition: Lathe rotates work; milling rotating cutter; drilling hole; shaping reciprocating tool; grinding abrasive; EDM/ECM/USM/LBM use distinct energy.
- Formula/key: `MRR formulas depend process; EDM thermal, ECM electrochemical, USM abrasive vibration, LBM laser`
- Diagram: Machine operation icons and tool/work motions.

## U8 — Metrology & Industrial Engineering
### Limits, fits and tolerances
- Definition: Tolerance is permissible size variation; fit describes assembly clearance/interference/transition.
- Formula/key: `Allowance=minimum clearance or maximum interference by convention; calculate limits explicitly`
- Diagram: Hole/shaft limit ranges with tolerance zones.

### Vernier, micrometer, sine bar, slip gauges and comparators
- Definition: Instruments measure dimensions/angles; comparator indicates deviation from standard rather than direct size in typical use.
- Formula/key: `Vernier least count=1 MSD−1 VSD; sine bar h=L sinθ`
- Diagram: Instrument diagrams with reading scales.

### Surface roughness
- Definition: Surface texture includes roughness, waviness and lay; Ra arithmetic average deviation commonly used.
- Formula/key: `Ra=(1/L)∫|y|dx`
- Diagram: Profile trace and mean line; Ra/Rz labels.

### PPC
- Definition: Production planning/control routes, schedules, dispatches and monitors production.
- Formula/key: `Capacity, routing, loading, scheduling, dispatching, follow-up`
- Diagram: Flowchart order to dispatch to feedback.

### EOQ and ABC inventory
- Definition: EOQ balances ordering and holding costs under assumptions; ABC prioritizes control by annual consumption value.
- Formula/key: `EOQ=√(2DS/H); annual demand D, order cost S, holding cost H/unit/year`
- Diagram: Inventory sawtooth and A/B/C categories.

### Method/time study
- Definition: Method study improves how work is done; time study establishes standard time with rating and allowances.
- Formula/key: `Standard time=normal time×(1+allowance fraction) depending allowance convention`
- Diagram: Operation process chart and stopwatch study.

### PERT/CPM
- Definition: Network planning finds paths and schedule; CPM deterministic durations; PERT probabilistic estimates.
- Formula/key: `PERT te=(a+4m+b)/6; variance=((b−a)/6)²; critical path longest duration`
- Diagram: Activity network with ES/EF/LS/LF and float.

### SQC control charts
- Definition: Control charts distinguish common-cause process variation from special causes; control limits are not specification limits.
- Formula/key: `Xbar/R, p, np, c, u charts based on data type/sample scheme`
- Diagram: Control chart with centre and UCL/LCL.

## B1 — MP GK & Power Sector
### MP geography, rivers and dams
- Definition: Map-based study of regions, river basins, major dams and energy infrastructure; learn location plus river/purpose.
- Formula/key: `No universal formula; map recall grid: location–river–district–purpose`
- Diagram: MP outline map with river/dam pins.

### MP power projects
- Definition: Recognize named thermal/hydro/solar projects in uploaded syllabus and associate district/site, type and operator.
- Formula/key: `Plant fact cards; update status from official annual reports`
- Diagram: Map cards for Satpura Sarni, Shri Singaji, Amarkantak Chachai, Sanjay Gandhi Birsinghpur, Indira/Bansagar/Gandhi Sagar, Rewa Ultra Mega Solar.

### MP history, culture, polity and current affairs
- Definition: Structured chronology, cultural heritage, state institutions and recent developments.
- Formula/key: `Timeline + place/person/event cards`
- Diagram: Interactive timeline and map.

## B2 — General Science (Class 10 practical)
### Physics practical concepts
- Definition: Units, motion, force, work-energy, electricity, optics, heat and measurement applications.
- Formula/key: `v=u+at; W=Fs cosθ; V=IR; P=VI; lens relation per sign convention`
- Diagram: Simple circuit, ray diagram, force vector.

### Chemistry practical concepts
- Definition: Atoms/molecules, reactions, acids/bases/salts, metals/nonmetals, carbon compounds and everyday chemistry.
- Formula/key: `Conservation of mass; mole n=m/M`
- Diagram: Reaction flow, pH scale and apparatus.

### Biology practical concepts
- Definition: Cell, tissues, life processes, reproduction, heredity, ecology and health basics.
- Formula/key: `Photosynthesis: 6CO2+6H2O→C6H12O6+6O2 (light/chlorophyll)`
- Diagram: Cell and food-chain diagrams.

## B3 — Reasoning
### Series
- Definition: Identify arithmetic, geometric, alternating, square/cube, prime or position-based pattern.
- Formula/key: `Check differences, ratios, alternating terms and n²/n³`
- Diagram: Number sequence ladder.

### Coding-decoding
- Definition: Map letters/numbers by shifts, reverse alphabet, positional values or substitution.
- Formula/key: `A=1…Z=26; Caesar shift ±k`
- Diagram: Alphabet strip and shift mapping.

### Analogy and relationships
- Definition: Infer same relation class: function, part-whole, cause, degree, sequence or category.
- Formula/key: `Relation statement before answer options`
- Diagram: Pair cards with relation labels.

### Direction sense
- Definition: Track turns and displacement using cardinal axes; distance path differs from net displacement.
- Formula/key: `Net displacement from coordinate components`
- Diagram: Compass grid and path arrows.

### Syllogism and Venn
- Definition: Represent categorical propositions as set relations; test conclusion validity.
- Formula/key: `No conversion of “some” to “all”; use diagram/model cases`
- Diagram: All/some/no overlapping circles.

### Seating arrangement
- Definition: Translate constraints into positions, adjacency, facing direction and conditional cases.
- Formula/key: `Table/grid with fixed anchor and case elimination`
- Diagram: Circular/linear seating chart.

## B4 — Quantitative Aptitude
### Percentage and ratio
- Definition: Percentage is per hundred; ratio compares same-unit quantities.
- Formula/key: `x% of y=xy/100; ratio a:b implies parts`
- Diagram: Bar model and proportion table.

### Profit/loss and interest
- Definition: Profit/loss compare cost and selling price; simple/compound interest depend time and compounding.
- Formula/key: `Profit%=100(SP−CP)/CP; SI=Prt/100; CI=P[(1+r/100)^n−1]`
- Diagram: CP/SP flow and interest growth graph.

### Time/work and speed/distance
- Definition: Rates combine; work rates add for independent workers; distance=rate×time.
- Formula/key: `If A takes x days rate=1/x; d=vt; relative speed`
- Diagram: Work tank and distance-time graph.

### Average, mensuration and DI
- Definition: Average=total/count; geometry formulas; interpret table/chart with units.
- Formula/key: `Mean=Σx/n; rectangle A=lb; circle πr²; cylinder V=πr²h`
- Diagram: Chart axes, units and geometry sketches.

## B5 — Hindi & English
### Grammar and vocabulary
- Definition: Basic grammar, parts of speech, tense/agreement, articles/prepositions, vocabulary and synonyms/antonyms.
- Formula/key: `Subject-verb agreement; tense consistency; context determines word sense`
- Diagram: Sentence parsing tree and vocabulary flashcard.

### Unseen passage
- Definition: Read passage for central idea, detail, inference, tone and vocabulary in context.
- Formula/key: `Evidence-based inference only`
- Diagram: Highlight claim, supporting detail and contrast words.

