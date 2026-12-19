# Machine Learning for Fluid Systems (ML4F)

## Scientific identity, research portfolio, team and strategic trajectory

**SAAS–ULB · VKI · UC3M | Reference dossier | Revised 13 December 2026**

Prepared from the previous version of this dossier, Miguel A. Mendez's academic application files, his CV of October 2026, the ML4F pages of mendezma.com as of 13 December 2026, the December 2026 group presentation, selected papers and lecture notes, the TWINSCOPE ERC Proof of Concept Part B (V6) and the submitted VLAIO Innovation Mandate (spin-off) application, together with earlier project discussions. **Internal working document. It includes confidential proposal material.** It is a working knowledge base, not an audited report or an official institutional statement. Figures carry their date; proposals, ongoing projects and commercial concepts are not completed results or commitments.

### What changed in this revision

- **Affiliation order.** Since 1 October 2026 Miguel A. Mendez's main appointment is at the Service d'Automatique et d'Analyse des Systèmes (SAAS) of the Brussels School of Engineering, Université libre de Bruxelles (ULB). ML4F is now described as a joint group of SAAS–ULB, VKI and UC3M, in that order.
- **Team.** The roster follows the current Projects/Team page of the website and the October 2026 CV. Pedro Marques defended his PhD and has left the group. David Barreiro is a former member. Jan Van den Berghe and Romain Poletti are now post-doctoral researchers, with Alessandro Grava. Several doctoral topics in the previous version were misattributed and are corrected.
- **Trajectory.** The ERC Proof of Concept TWINSCOPE and the VLAIO Innovation Mandate on agentic AI are developed in detail in a new Section 7, which now forms the centre of the strategic part of the dossier.
- **Facts updated.** Publication status (several 2026 journal papers, the Reinforcement Twinning paper now submitted to *CMAME*), citation metrics, the ERC grant period, the Carlomagno Award and the inaugural Flow Control lecture series.

## Executive summary

Machine Learning for Fluid Systems (ML4F) is a research group led by Miguel A. Mendez. Since October 2026 its leader's main affiliation is the Service d'Automatique et d'Analyse des Systèmes (SAAS) at ULB, where he is *chargé de cours* (full time). He remains Associate Professor (20%) in the Environmental and Applied Fluid Dynamics Department of the von Karman Institute for Fluid Dynamics (VKI) and *Profesor Honorífico* at the Experimental Aerodynamics and Propulsion Lab of Universidad Carlos III de Madrid (UC3M). The group spans the three institutions: SAAS brings automatic control, estimation and doctoral training; VKI brings the experimental facilities, the Research Master and the industrial and aerospace interface; UC3M brings experimental aerodynamics and a long collaboration on data-driven fluid mechanics.

ML4F combines fluid mechanics, thermodynamics, applied mathematics, experimental diagnostics, scientific machine learning and control. Its distinctive proposition is to keep the physical structure of engineering models and to learn from data only what that structure leaves uncertain: closures, coefficients, unobserved states. The work ranges from fundamental fluid phenomena to open-source software, instrumented experiments and models and controllers that run in real time.

The research can be read along five connected axes: (1) interfacial dynamics and transfer phenomena; (2) advanced diagnostics, data processing and modal analysis; (3) fluid dynamics of energy and propulsion systems; (4) hybrid physics-based/data-driven modelling; and (5) hybrid model-based/model-free control. They are complementary: physical understanding and the ability to measure remain prerequisites for adaptive systems.

The flagship programme is the ERC Starting Grant RE-TWIST (ERC-2024-STG, €1.5 million, 2025–2030), which develops **Reinforcement Twinning (RT)**: the reciprocal learning of a digital twin and a control law. Recorded trajectories are replayed to identify the twin, the twin designs excitations that inform its least-determined parameters, and its virtual experiments guide the search for better control laws, while measurements from the real system correct the twin. The latest formulation is in a paper submitted to *Computer Methods in Applied Mechanics and Engineering* in November 2026. Doctoral research is validating RT on floating wind turbines, variable-pitch propellers and drones, sloshing mitigation and cryogenic tanks.

**The trajectory has now moved beyond the scientific framework.** Two 2026 proposals address what stands between RT and industrial use:

- **TWINSCOPE** (ERC Proof of Concept, 18 months) addresses physical integration. It is an assessment and deployment layer that leaves an installation's existing controller in place and acts only through its reference. In shadow mode it identifies the twin from routine operation and reports which parameters remain unresolved; it then designs an excitation, within boundaries set by the facility owner, that makes them identifiable. The same recorded data train RT control laws offline. It will be tested on a scaled wind turbine and a small drone, and it supports a tiered assessment service.
- **Agentic AI for Reinforcement Twinning** (VLAIO Innovation Mandate, spin-off track, 24 months) addresses the expert knowledge bottleneck. An advisory agent and an executive agent, grounded in a provenance-aware memory of validated RT engineering experience, would help engineers configure, execute and interpret digital-twin workflows on new problems, deployable locally on the client's infrastructure. Three decision gates lead to a spin-off decision.

Together with RE-TWIST, the two proposals describe a path from algorithms (RE-TWIST) through physical integration (TWINSCOPE) to reusable engineering workflows (VLAIO), with a VKI spin-off as the intended vehicle. Their award status is not established in the available record, and neither is a commercial product.

Other contributions include multiscale proper orthogonal decomposition (mPOD), meshless reconstruction and statistics for particle-based velocimetry, sparse and virtual sensing, physics-constrained thermal turbulence closures, aerodynamic reduced models, ejector dynamics, and experimental work on liquid films, wetting and non-isothermal and cryogenic sloshing. MODULO and SPICY disseminate part of this as open-source Python software. Teaching is substantial: the Data-Driven Fluid Mechanics specialisation of VKI's Research Master, courses at ULB and UC3M, and international lecture series including Hands-on Machine Learning for Fluid Dynamics (more than 700 participants since 2021) and the inaugural Flow Control series (2026).

As of December 2026 the group comprises its leader, three post-doctoral researchers, nine in-house PhD candidates, one PhD in international co-supervision, four Research Master students, a regular flow of visiting PhDs and internship students, and seven completed PhD theses.

## 1. Institutional identity and leadership

### 1.1. A joint group of SAAS–ULB, VKI and UC3M

ML4F originated at VKI, where experimental facilities, graduate training and fluid-dynamics expertise made it possible to connect algorithm development with physical problems. Its centre of gravity has since moved towards dynamical systems, estimation, optimisation and control, and with it towards ULB. The move became formal on 1 October 2026, when Miguel A. Mendez joined SAAS as *chargé de cours*. Since then the public description, on mendezma.com and in the CV, is of a joint research group of three institutions, with SAAS first.

**SAAS–ULB (main affiliation).** SAAS is the automatic control and systems analysis department of the Brussels School of Engineering. The 2025–2026 application material already described a progressive integration: at the time of writing, five of the eight ERC researchers were based at SAAS and about half of the ERC budget was allocated at ULB. In the December 2026 group presentation, Grava (post-doc) and three PhD candidates co-supervised by Emanuele Garone (Randino, De Maria and Lecomte) are marked as SAAS. ULB gives the group doctoral training, a strong setting for control, estimation and machine learning, and research links to the Aero-Thermo-Mechanics Laboratory (ATM) and the Transfers, Interfaces and Processes group (TiPS). The SAAS environment is directly relevant to the new trajectory. Its expertise in constrained control, notably reference and command governors (Garone), matches TWINSCOPE's choice of reference governing to keep designed excitations within operating boundaries. Its expertise in residual-based fault diagnosis and health monitoring (Kinnaert) and in model predictive control (Falcone, according to the SAAS website material prepared in November 2026) matches the monitoring and model-based control tiers that TWINSCOPE envisages. These are synergies to develop, not existing joint projects. [S1–S3, S22, D4]

**VKI (Associate Professor, 20%).** VKI is an international non-profit institute for postgraduate education and research in fluid dynamics, with more than 50 experimental facilities and wind tunnels according to the VLAIO application. It hosts most of the group's experiments, the Research Master (where Mendez leads the Data-Driven Fluid Mechanics specialisation), the lecture series and the industrial and aerospace interface. TWINSCOPE refers to the intended company as a VKI spin-off, and the VLAIO application (a Flemish spin-off mandate) relies on VKI's legal, research-strategy and management functions for IP, licensing and spin-off preparation. [S20, S21, S22]

**UC3M (Profesor Honorífico since February 2025).** The appointment is at the Experimental Aerodynamics and Propulsion Lab, Department of Aerospace Engineering, and builds on a long collaboration with Stefano Discetti and Andrea Ianiro. Monteiro and Ahizi are doctoral candidates of UC3M. Mendez gives yearly mini-courses in UC3M's doctoral programme (for example, *From Optimal Control to Learning-Based Control*, June 2026) and co-directs the Flow Control lecture series with Discetti. [S23]

The logic of the three-way structure is complementarity, not duplication: methodological development, doctoral training and rapid prototyping at ULB; physical validation, specialised infrastructure, international recruitment and industrial links at VKI; experimental aerodynamics and doctoral teaching at UC3M. Formal agreements between the institutions, employment arrangements and the allocation of ERC resources after October 2026 should be confirmed from official records before external use.

### 1.2. Miguel A. Mendez

**Current positions (CV, October 2026):** *chargé de cours* (full time), SAAS, Brussels School of Engineering, ULB (October 2026–present); Associate Professor (part time, 20%), VKI, Environmental and Applied Fluid Dynamics Department (May 2023–present); *Profesor Honorífico*, Experimental Aerodynamics and Propulsion Lab, UC3M (February 2025–present).

**Previous positions:** Honorary Lecturer (interim), ULB (2024–2026); Assistant Professor, VKI (2019–2023); post-doctoral researcher, VKI and Université Paris 13 (2018–2019).

**Education:** BSc in Mechanical Engineering (L'Aquila, 2009); MSc in Energy and Nuclear Engineering (Florence, 2012, 110/110 cum laude, with an Erasmus year at ETSI Sevilla); Research Master in Experimental Fluid Mechanics (VKI, 2013, von Karman Prize); PhD in Engineering (ULB, 2018), on gas jets impinging on falling liquid films, supervised by Jean-Marie Buchlin.

His research combines rigorous mathematical formulation with experimental validation and engineering interpretation. A recurring feature is the development of general numerical and learning techniques in response to specific physical problems. His background in experimental fluid mechanics shows in the emphasis on sensing, measurement quality, uncertainty and real-world implementation, and his teaching and software activities feed directly into the research.

**Distinctions (individual, not group awards):** Carlomagno Award 2026 for young researchers (22nd International Symposium on Flow Visualization, award lecture in Madrid, July 2027); ERC Starting Grant (2024 call); Emerging Leader 2022 and Outstanding Paper 2020 (*Measurement Science and Technology*); Solvay PhD Thesis Award for Research Excellence (2019); AFVL PhD Thesis Award for laser diagnostics; Theodore von Karman Prize. He has served on 13 PhD committees and on the scientific committees of the European Coating Symposium, AI Fluids and ISFV. [S23]

## 2. Research philosophy and evolution

### 2.1. Physical understanding as the starting point

Many engineering models take their structure from conservation of mass, momentum and energy but depend on empirical or approximate closures. A wind turbine model needs power and thrust coefficients; a cryogenic tank model needs heat- and mass-transfer correlations; a sloshing model needs effective damping and restoring forces; a turbulence model needs stress and flux closures. These are hard to predict from first principles at the resolution and cost that engineering decisions allow.

ML4F uses data to improve these components without discarding established physical structure. A model can remain low-dimensional, interpretable and cheap while its uncertain constitutive relations adapt to the operating conditions. This matters most outside the regime in which traditional correlations were calibrated, and when experimental and numerical datasets of different cost, fidelity and bias must be combined.

### 2.2. Five connected scientific axes

- **Interfacial dynamics and transfer phenomena:** liquid films, gas–liquid interaction, wetting, moving contact lines, sloshing and coupled thermal phenomena. They supply the physical understanding and experimental evidence on which hybrid models rest.
- **Advanced diagnostics and data processing:** optical measurements, signal processing, dimensionality reduction, meshless reconstruction and inference from scattered observations.
- **Fluid dynamics of energy and propulsion systems:** wind turbines and farms, unsteady propeller and airfoil aerodynamics, flapping-wing flight, ejectors, thermal systems and cryogenic storage. They provide the engineering problems and demanding validation environments.
- **Hybrid data-driven modelling:** physics-constrained regression, learned closures, surrogates, reduced-order models, system identification and data assimilation.
- **Hybrid model-based/model-free control:** adaptive and optimal control, reinforcement learning and Reinforcement Twinning, where a model must remain useful as control changes the system it describes.

Researchers and projects routinely span several axes; the map is not a set of administrative divisions. [S2]

### 2.3. From describing a flow to steering an engineering system, and to deploying it

Early work on jet wiping required high-speed visualisation, time-resolved velocimetry and quantitative analysis of instabilities. This motivated advances in modal analysis, signal processing and meshless reconstruction, which later served other flows and inference from sparse observations. The same experience fed data-enhanced low-order models of fluid and energy systems. Once a model is fast enough to run alongside an experiment, it can support estimation, forecasting and control.

The narrative therefore runs from measurement to understanding, representation, prediction and action. Reinforcement Twinning is where these directions converge. Since 2026 the narrative has gained a further step, **deployment**: bringing the reciprocal learning loop to installations that already operate under their own controllers (TWINSCOPE), and making the engineering judgement needed to configure it reusable beyond the people who developed it (VLAIO). Section 7 develops this step. It extends the research programme rather than replacing basic fluid mechanics or diagnostics research.

## 3. Methodological expertise

### 3.1. Scientific machine learning and physics-constrained regression

The group works with a broad repertoire of regression methods: linear and regularised least squares, radial basis functions (RBFs), neural networks, Gaussian processes, kernel methods and parsimonious parametrisations. The representation is chosen according to physical constraints, data availability, numerical tractability and the final use, not by default.

Physical knowledge can enter a model in several ways: through the inputs (nondimensionalisation, invariants); the architecture (tensor bases, symmetry, realisability); the loss (penalties on residuals or derivatives); hard constraints (equality constraints and Lagrange multipliers); or the governing equations themselves, learning only the missing closure. The chapters *Fundamentals of Regression* and *Learning with Physics Constraints* (VKI, 2025) illustrate these options on flow reconstruction, turbulence modelling and dynamic system identification. For example, an RBF representation of a velocity field has analytic derivatives, so incompressibility and boundary conditions can be imposed directly; a learned aerodynamic coefficient can be embedded in a physical equation for rotor dynamics rather than learning the whole state transition. [S5, S6]

Uncertainty and generalisation are treated as central concerns: Gaussian-process uncertainty within its statistical assumptions, deep ensembles, sensitivity analysis and multi-fidelity training. These help assess reliability; none guarantees extrapolation or safety under arbitrary conditions.

### 3.2. Modal analysis and dimensionality reduction

A long-established line concerns coherent structures in large datasets: Proper Orthogonal Decomposition (POD), Dynamic Mode Decomposition (DMD) and spectral and time–frequency analyses. The group's distinctive contribution is the **multiscale POD (mPOD)**, introduced in the *Journal of Fluid Mechanics* in 2019, which combines POD's optimality with scale separation so that modes can be associated with selected frequency ranges while remaining orthogonal. It has been applied to impinging jets, jet wiping, cylinder wakes and combustion instabilities, and is disseminated through MODULO. A fast spectral formulation of mPOD via cross-structured spectral matrices (Belda et al.) is under review at *Computer Physics Communications*.

Meshless modal analysis of irregularly sampled data uses RBF-based inner products so that decompositions need no common grid. Two papers consolidate this line: Tirelli et al., *Proc. R. Soc. A* (2025), on meshless POD from scattered data, and Ratz, Parente and Mendez, *Computers & Fluids* (2026), on meshless data-driven decompositions with RBF-based inner products. [S8, S23]

### 3.3. Meshless reconstruction, super-resolution and statistics

Particle tracking velocimetry, especially in 3D, gives scattered measurements; interpolating to a grid and differentiating introduces smoothing and derivative errors. ML4F has developed a meshless workflow based on constrained RBF regression: the field is represented analytically, physical constraints are applied directly, and pressure is recovered by integrating the pressure Poisson equation (Sperotto, Pieraccini and Mendez; SPICY). The original paper is a numerical methodological demonstration. [S9]

Binless statistics for ensemble PTV (Ratz and Mendez) use ensemble regression and partition of unity to obtain analytic mean and turbulent statistics without spatial bins, assessed on synthetic flows and a four-camera underwater jet. Extensions are now published: adaptive RBFs for data-tailored statistics (Rigutto, Ratz and Mendez, *Experiments in Fluids*, 2026) and super-resolution via constrained RBFs with K-nearest-neighbour densification (Tirelli et al., *Physical Review Fluids*, 2026). [S10, S23]

### 3.4. Reduced-order and low-order modelling

The group distinguishes simplified physical descriptions (lumped, integral or one-dimensional models) from projection-based models built from high-dimensional data. Examples of the first include integral thin-film equations, equivalent mechanical sloshing models, quasi-steady aerodynamic surrogates, low-order turbine dynamics, one-dimensional ejector models and lumped thermodynamic tank models; examples of the second include POD-based models of blade deformation and Lagrangian reduced models for free-surface flows (current work includes efficient Galerkin projection in Lagrangian ROMs for sloshing). The aim is speed without uncontrolled loss of fidelity, using data-driven closures, model correction and estimation.

### 3.5. Data assimilation, state estimation and virtual sensing

A central concern is inferring what cannot be measured directly. ML4F uses Kalman filtering and its extensions, stochastic estimation, variational and optimisation-based methods, and physically constrained reconstruction. In thermal systems, this means inferring effective heat-transfer coefficients and unobserved thermal states from pressure and temperature signals: real-time identification of sloshing-induced heat and mass transfer is now published (Ahizi et al., *Int. J. Heat Mass Transfer*, 2026). In aeroelasticity, it means reconstructing a blade's distributed deformation from a few sensors: POD-based sparse stochastic estimation with Kalman fusion reconstructed 3D deflection and acceleration from three measurement locations in a synthetic validation environment (Schena et al., *Journal of Sound and Vibration*, 2026). This is evidence of sparse reconstruction under the tested conditions, not of a certified field monitoring system. Ongoing doctoral work develops URANS data assimilation for 3D velocimetry of low-Reynolds propellers (Ratz). [S11, S23]

### 3.6. System identification, optimisation and control

System identification builds dynamical models from input–output trajectories. The group uses nonlinear physical state-space models, RBF closures, recursive least squares, adjoint-based identification and other optimisation tools. Identifying an uncertain physical coefficient is often more informative than fitting a black-box model, particularly when the coefficient enters a control law. The nonlinear identification of waked wind turbines (Randino et al., *Data-Centric Engineering*, 2026) is a published example on wind-tunnel experiments.

The control research spans model-based controllers, optimal control, Bayesian optimisation of parametrised policies and model-free reinforcement learning. The 2026 chapter *From Optimization to Learning: a unified perspective on control algorithms* (in *Flow Control*, eds. Mendez and Discetti, VKI) connects Pontryagin's principle, adjoint policy search, LQR, robust control, online identification, Bayesian optimisation, Q-learning and actor–critic methods in one feedback-driven view, with tutorials on tuned mass damping, wind turbine identification, adaptive control and pressure control in energy storage. A related line combines Bayesian optimisation with IPOPT for constrained optimisation (Kyriakidis, Bähr and Mendez, *Optimization and Engineering*, 2025). The group does not advocate one optimiser; the choice depends on model access, derivatives, noise, constraints and the cost of evaluations. [S7, S15, S23]

**What 2026 adds: identifiability under existing control.** Two topics that were background so far are becoming central to the trajectory: identifiability analysis (which parameters the data actually constrain, measured for instance by marginal Fisher information) and optimal experimental design (which excitation best informs the least-determined parameters, e.g. E-optimal design). TWINSCOPE makes both explicit, in the harder setting of closed-loop data where an existing controller suppresses the very variations that carry information (Section 7.2).

## 4. Reinforcement Twinning: the flagship research framework

### 4.1. Motivation

Engineering assets increasingly operate under variable and off-design conditions. Models built offline for nominal conditions drift with environmental variability, ageing, unmodelled physics or changes in operation. High-fidelity simulation is too expensive for the control loop; fast low-order models may not stay accurate; purely model-free learning needs many physical interactions and ignores prior knowledge.

Reinforcement Twinning (RT) uses the complementary strengths of model-based and data-driven methods. Its defining principle is **bidirectional learning between an adaptive model and the control policy**, not the use of a simulator to train a controller offline. It was introduced in Schena et al., *Journal of Computational Science* 82 (2024), 102421. [S12]

### 4.2. Architecture and current formulation

RT has three components: the physical system, a continuously updated physics-based digital twin with parametrised closures, and a control agent with model-based and model-free branches coordinated by a supervisory referee. A typical cycle:

1. Observe the system and estimate its state from the available measurements.
2. Compare measured and predicted trajectories; identify uncertain closures or parameters from the discrepancy.
3. Use the updated twin to evaluate or optimise a policy, exploiting model sensitivities where available.
4. Learn from actual interactions through a model-free branch, rather than assuming the twin is correct.
5. Arbitrate between the policy proposals and collect further observations.
6. Repeat as evidence accumulates and conditions change.

The latest formulation is in **Mendez, Schena, Poletti, Lecomte, Randino and Van den Berghe, "Reinforcement Twinning via Twin-Calibrated Bayesian Policy Search and Replay-Driven Identification"** (arXiv:2611.03540, submitted to *Computer Methods in Applied Mechanics and Engineering*, November 2026). As summarised in the 2026 proposals, recorded trajectories are replayed through the twin to identify it (a synchronisation interval aligns the twin's state with the measurements, then a free prediction under recorded inputs is compared with them); the twin designs excitations that inform its least-determined parameters; and its virtual experiments guide a Bayesian search for better control laws, with a reward surrogate calibrated by the twin and corrected by sparse physical evaluations. The VLAIO application describes the latest formulation as extending RT to partially observed systems with persistent model error through state synchronisation, identification from factual trajectories, counterfactual virtual experiments and trust-aware policy search. The 2026 chapter *Reinforcement Twinning: Towards a Bidirectional Learning Framework for Model Updating and Policy Optimization* (in *Flow Control*, VKI) gives the teaching version with reproducible case studies. [S13, S20, S21, S24]

### 4.3. Modelling-to-control and control-to-modelling

**Modelling-to-control** exploits the twin's trajectories, sensitivities and constraints to guide policy improvement and reduce costly physical trials; in a differentiable twin, adjoint methods give gradients of cumulative performance. **Control-to-modelling** uses the data generated by the controller to improve the twin: a policy determines which states are visited and which mechanisms are excited, and an excitation designed to reduce model uncertainty produces deliberately informative trajectories. The key point is that identification and policy learning are interdependent: a fixed calibration dataset may not represent the operating distribution induced by a new policy. Discussions on policy-consistent, replay-driven identification for UAVs (June 2026) explored exactly this. [S13, D1]

### 4.4. Multi-fidelity and collective twinning

Multi-fidelity extensions combine sparse physical evaluations with cheaper twin evaluations through probabilistic reward surrogates: the model guides exploration, the measurements correct its bias. Lecomte and Mendez presented a *Bayesian Reinforcement Twinning* framework, multi-objective and multi-fidelity, in 2026. The ERC vision also extends RT from single devices to collections of similar systems (turbines in a farm, rotors, tanks), each with a local twin and policy that share information. These are research directions, not established guarantees of sample efficiency. [S3, S13, S23]

### 4.5. Evidence so far

- **Numerical:** the founding paper (2024); the CMAME submission (2026); the reproducible floating-turbine tutorial in the 2026 chapter.
- **Experimental proofs of concept:** RT for attitude control of multirotor drones (Lecomte et al., 1st International Symposium on AI and Fluid Mechanics, Chania, 2025); RT for hybrid control of flapping-wing drones (Poletti et al., under review at *Data-Centric Engineering*, arXiv:2505.18201).
- **Ongoing doctoral validation** on floating wind turbines, variable-pitch propulsion, semi-active sloshing mitigation and cryogenic tanks (Section 5).

An important boundary, stated explicitly in TWINSCOPE: **RT has so far been developed without an active controller in the loop.** Extending it to closed-loop data, where an existing controller shapes the inputs and limits what can be identified, is a new scientific problem and the core of the Proof of Concept.

### 4.6. What RT does and does not claim

RT is an architecture for bringing together identification, assimilation, optimal control and model-free learning. It is not a new name for a digital shadow, a static surrogate, offline simulation-based training or model predictive control. It does not imply that learning replaces conservation laws, existing controllers or engineering judgement. Real deployment must address safe exploration, actuator limits, observability, identifiability, robustness, time delays, failure handling and the cost of model updating. A supervisory referee is not a stability or safety certificate. A well-determined parameter is not necessarily a correct one: when the model structure is incomplete, identification can pin down values that compensate for missing physics.

## 5. Engineering applications and experimental research

### 5.1. Wind energy, wind farms and floating turbines

Wind turbines must balance energy capture, rated-power regulation and load mitigation across changing winds; wakes, turbulence and blade flexibility make simplified aerodynamic maps unreliable, and floating turbines add coupling with platform motion under wind and waves.

- **Model-free control (numerical).** Schena et al. compared reinforcement learning and Bayesian optimisation with a PI/PID baseline on the NREL 5 MW turbine in a BEM environment (ECCOMAS 2022), reporting improved power capture and reduced loads in the investigated numerical conditions. This is a simulation study, not a measured gain on a commercial turbine. [S14]
- **Nonlinear identification on experiments (published).** Randino, Schena, Coudou, Garone and Mendez (*Data-Centric Engineering*, 2026) built power-coefficient maps with compact RBF and polynomial bases embedded in first-order rotor dynamics, validated in a tandem arrangement and a turbulent wind-farm configuration. In the tandem case, a torque controller based on the identified model improved tip-speed-ratio tracking and power stability over the compared BEM and steady-state models. [S15]
- **Blade monitoring.** POD-based sparse stochastic estimation of blade deflections (*Journal of Sound and Vibration*, 2026), validated on high-fidelity simulations with synthetic noisy measurements. [S11]
- **Floating turbines (ongoing).** Randino's PhD (ULB, SAAS) is on RT of floating wind turbines; current Research Master projects address control and RT under pitch and roll motion (Marechal) and real-time data-driven modelling (Colonval). An open Master topic investigates active motion control of a scaled semi-submersible platform with water-filled chambers. The 2026 RT chapter includes a reproducible tutorial on stabilising a floating turbine in stochastic wind and waves.
- **TWINSCOPE.** A scaled wind turbine in a small wind tunnel, under a tuned conventional controller, is one of the two Proof of Concept demonstrators (Section 7.2).

### 5.2. UAV propulsion, variable-pitch propellers and unsteady aerodynamics

Variable-pitch propellers (VPPs) add an actuation channel to rotor speed and can improve thrust modulation, efficiency and manoeuvrability, but bring transient aerodynamics and coupled actuator dynamics. Their use in a feedback loop needs compact force and torque models that remain representative during rapid changes of pitch, speed and inflow.

This has become one of the most populated lines of the group. Grava (post-doc, VKI/ULB, ERC) works on the aerodynamics and reduced-order modelling of VPPs; his PhD (January 2026) combined experiments and numerics on drone aerodynamics at the propeller level, and his post-doctoral work applies RT to micro-drones in cluttered environments, identifying aerodynamic interactions with obstacles. Poletti (post-doc, VKI, ERC) works on digital twinning and reinforcement learning for optimal control allocation of VPPs. Lecomte (PhD, ULB, SAAS) works on RT for real-time control of variable-pitch quadcopter propulsion. Ratz (PhD, ULB) develops URANS data assimilation for 3D velocimetry of low-Reynolds propellers, with experimental work on accelerating and decelerating propellers in hover (arXiv:2611.07862, under review at *Aerospace Science and Technology*). Grasev (University of Defence, Brno) identifies VPP dynamics with Wiener models. An open Master topic targets low-order dynamic modelling of VPPs under rapid RPM and pitch transients. A small drone is the second TWINSCOPE demonstrator, with ground-effect and payload-change scenarios (Section 7.2). [S20, S22, S23]

### 5.3. Bio-inspired and flapping-wing aerodynamics

Flapping wings rely on unsteady lift mechanisms (leading-edge vortices, rotational circulation, added mass, wake interaction) that steady correlations cannot represent. Calado, Poletti, Koloszar and Mendez built a quasi-steady reduced model from overset-grid CFD of hovering wings, with a two-stage ridge/Gaussian-process regression; it was most effective for smooth kinematics with a stable leading-edge vortex. Subsequent work coupled rigid-body dynamics with OpenFOAM for flight-performance analysis (Poletti et al., *OpenFOAM Journal*, 2026) and applied RT to hybrid control of flapping-wing drones (under review at *Data-Centric Engineering*). [S16, S23]

### 5.4. Sloshing dynamics and control

Sloshing affects vehicle stability, structural loads and propellant management; with thermal gradients and phase change it also alters heat and mass transfer. ML4F works on both physics and control:

- **Regime maps** for horizontal cylindrical tanks under vertical acceleration (Monteiro et al., *Physical Review Fluids*, 2026), and microgravity experiments on non-isothermal sloshing (Monteiro et al., *Exp. Therm. Fluid Sci.*, 2025).
- **Meshless CFD and reduced-order modelling** of cryogenic sloshing in conformal tanks for hydrogen aviation (Ahizi, PhD at UC3M); Lagrangian ROMs for sloshing (current internship work).
- **Spacecraft coupling:** a partitioned fluid–structure solver for two-phase sloshing and flexible spacecraft dynamics (Zucchelli et al., under review at *Aerospace Science and Technology*), within Zucchelli's PhD at ISAE-SUPAERO on modelling and control of sloshing for new-generation space missions.
- **Control:** De Maria's PhD (ULB, SAAS) develops adaptive control of sloshing in partially filled tanks with semi-active baffles and RT; data-driven state estimation from sparse measurements is a current Research Master topic (Bukowski). Earlier work on tuned oscillating baffles and sloshing mitigation in microgravity provides the experimental background.

The ERC work package moves towards semi-active devices with adjustable damping or stiffness, with RT updating the effective sloshing model and learning the actuation. [S2, S3, S22, S23]

### 5.5. Cryogenic propellant storage and thermodynamic control

Heat ingress, natural convection, stratification, evaporation, condensation and sloshing affect tank pressure and boil-off in space propulsion and liquid-hydrogen applications. The line combines experiments, inverse modelling, reduced thermodynamic models and learning:

- Scaling of heat and mass transfer in cryogenic tanks under static conditions and lateral sloshing (Marques et al., *Applied Thermal Engineering*, 2025); sloshing-induced pressure drop with flow visualisation (Marques et al., *Int. J. Heat Mass Transfer*, 2026); physics-integrated neural network modelling of heat and mass transfer (Marques, Ahizi and Mendez, under review at *Energy*).
- Self-pressurisation with segregated modelling (Barreiro-Villaverde et al., *Int. J. Heat Mass Transfer*, 2026).
- Real-time identification of sloshing-induced heat and mass transfer (Ahizi et al., *Int. J. Heat Mass Transfer*, 2026), with an extended Kalman filter identifying Nusselt numbers.
- Digital twinning and control for the thermal management of cryogenic tanks (Monteiro, PhD at UC3M), including thermodynamic venting systems.

The ERC hybrid thermodynamic twin combines 0D/1D models with online updates of thermal and phase-change closures, targeting pressure regulation, venting, recirculation, re-injection and de-stratification, validated on instrumented liquid-nitrogen experiments. Validation on nitrogen does not by itself establish applicability to hydrogen or oxygen. This line is a strong illustration of the group's philosophy: conservation laws give the structure, experiments reveal the missing mechanisms, estimation identifies the closures, and the adaptive model supports operational decisions. [S2, S3, S23]

### 5.6. Thin films, coating, wetting and contact lines

This line predates the digital-twinning programme and remains a substantive expertise. In galvanisation, gas jets remove excess liquid metal from a moving strip, generating waves and thickness non-uniformities. Experiments combining high-speed imaging, time-resolved PIV and film-thickness measurement, and integral thin-film models (BLEW), characterised falling films, oscillating impinging jets and jet–film coupling. The connection to the learning-and-control agenda is now published: integral modelling and reinforcement-learning control of 3D liquid-metal coating on a moving substrate (Pino et al., *Physical Review Fluids*, 2026). Rigutto's PhD (ULB) addresses the origin and control of localised defects in inertial wetting and dip coating, with deflectometry-based interface reconstruction; a current Research Master project (Reviglio) studies surface-roughness effects on wetting failure and air entrainment; an open Master topic develops non-intrusive diagnosis of interface waves in the AMELIE facility. [S2, S22, S23]

### 5.7. Turbulence, heat-transfer closures and aeroacoustics

Fiore and collaborators developed neural-network algebraic heat-flux models with tensor-invariant features and realisability constraints for low-Prandtl flows, then addressed the mismatch between DNS training inputs and RANS deployment inputs by training on multiple fidelities (*Physical Review Fluids*, 2025). Dominique, Van den Berghe, Schram and Mendez developed neural-network predictors of wall-pressure spectra beneath turbulent boundary layers, with deep-ensemble uncertainty and sensitivity analysis. [S17, S18]

### 5.8. Ejectors, ships and other thermal and energy systems

- **Ejectors:** one-dimensional unsteady gas-dynamic models and the choking mechanism in supersonic ejectors, from a one-dimensional analysis of RANS simulations (Van den Berghe, Mendez and Bartosiewicz, *Journal of Fluid Mechanics*, 2026).
- **Ships:** multi-fidelity prediction of wind loads on container ships in harbours (Fiore et al., *Ocean Engineering*, 2026), following a Research Master project on multi-fidelity ROMs of wind loads on ships. The group's presentations also show a ship-dynamics example linking an experiment to a virtual model in real time. Whether the two are the same activity, and whether closed-loop control has been demonstrated, is not established; the safe formulation is "real-time experiment–model coupling for ship-motion prediction, with a model that can also support control". [S23, D2]
- **Other directions** of different maturity: Bayesian optimisation with IPOPT for energy systems, synthetic fuels (co-authorship of a roadmap on decarbonising energy-intensive industries, *J. Phys.: Energy*, 2026), hydrogen leakage, hypersonic re-entry surrogates (Gkimisis et al.), hypoplastic soil calibration, Koopman analysis of Burgers' equation, cavitation, combustion instabilities and particle-laden flows. These show transferability rather than permanent programmes. [S19, S23]

## 6. ERC Starting Grant RE-TWIST

RE-TWIST (*REinforcement TWInning SysTems: from collaborative digital twins to model-based reinforcement learning*, ERC-2024-STG, CORDIS project 101165479) is a €1.5 million grant running 2025–2030, until 31 January 2030. *(The previous version of this dossier gave February 2024 as the launch date; the CV gives 2025–2030 and the group presentation gives the end date. Confirm the start date from the grant agreement.)* It is the scientific anchor, not the group's entire portfolio. Its objective is a framework in which physical models and control policies co-evolve through interaction with real systems. [S1–S3, S23]

- **WP1, RT architectures and algorithms:** real-time learning of closures, state estimation and policy optimisation; numerical environments for comparing strategies; embedded implementation (microcontrollers, sensor and actuator interfaces, real-time computation). The CMAME submission is the main WP1 output so far.
- **WP2, floating wind turbines:** coupling of rotor aerodynamics, platform motion and disturbances; adaptive models and learning-enhanced pitch, torque and platform control on laboratory-scale turbines. (Randino)
- **WP3, variable-pitch propellers and UAVs:** blade-element or vortex-based models with learned corrections for transients; gust rejection, efficiency and cooperative multirotor control on dedicated benches and an instrumented drone stand. (Grava, Poletti, Lecomte, Ratz)
- **WP4, sloshing control:** physics-based sloshing models with data-driven updates, coupled with semi-active mitigation; particle-based simulation and an instrumented sloshing platform. (De Maria, Ahizi)
- **WP5, thermodynamic venting systems:** adaptive thermodynamic models of cryogenic storage with real-time identification of heat- and mass-transfer closures; pressure, venting, recirculation and re-injection control on cryogenic experiments. (Monteiro, Ahizi)

The names in brackets indicate the main current contributors according to the team page and doctoral topics; they are not formal work-package assignments. The same methods meet very different timescales: fast aerodynamic disturbances, coupled mechanical sloshing modes and slow thermal dynamics with phase change. The common challenge is to learn a fast and reliable model from operational data, use it for decisions, and improve it through further interaction. The ERC-funded doctoral research validates RT on representative laboratory facilities that, as TWINSCOPE notes, mostly do not have a pre-existing controller; that is what distinguishes it from the Proof of Concept. [S3, S20]

## 7. The current trajectory: from Reinforcement Twinning to deployable engineering

### 7.1. Three bottlenecks, three programmes

RE-TWIST answers a scientific question: can models and policies learn from each other on a real system? Answering it does not make RT usable in industry. Two further bottlenecks remain, and each 2026 proposal targets one:

- **Physical integration.** Real installations already run with fixed sensors, a controller tuned by domain experts and operating boundaries set by the owner. Replacing that configuration is disruptive, costly and potentially unsafe, and a well-tuned controller keeps the system near its set point, so routine data say little about parts of its dynamics. Today, finding out what a twin could learn requires building and integrating it first, at full cost.
- **Expert knowledge.** Transferring RT from one application to another still requires an experienced researcher to decide which components to use, how to configure them, which experiments are informative, whether poor performance comes from parameter uncertainty or model inadequacy, and when an apparent success should be rejected. That judgement stays with the people who solved each problem.

| Programme | Central question | Intended outcome | Status in the available record |
|---|---|---|---|
| **RE-TWIST** (ERC Starting Grant) | How can models and policies learn reciprocally from a real system? | RT algorithms and software, scientific understanding, numerical and laboratory validation | Funded, 2025–2030 |
| **TWINSCOPE** (ERC Proof of Concept 2026, 18 months) | What can be learned from an installation under its existing controller, and which excitation within the owner's boundaries would reveal the rest? | A generic, low-intrusion assessment and deployment layer, demonstrated on two physical systems; a tiered assessment service | Proposal (V6 is the latest version supplied); award not established |
| **Agentic AI for RT** (VLAIO Innovation Mandate, spin-off, 24 months) | Can validated engineering experience, used by AI agents, measurably reduce the expert effort of building twins for new problems? | Advisory and executive agents, a provenance-aware experience base, local deployment, a business plan and a spin-off decision | Submitted; award not established |

Read together: RE-TWIST develops the science, TWINSCOPE makes the first contact with an existing installation technically bounded and commercially approachable, and the VLAIO mandate makes the surrounding expert work repeatable. A spin-off from VKI is the intended vehicle for both. Each proposal states that it does not depend on the outcome of the other. [S20, S21]

### 7.2. TWINSCOPE: low-intrusion assessment and deployment of RT on existing installations

**Identity.** *Low-intrusion assessment and deployment of Reinforcement Twinning on existing installations (TWINSCOPE)*, ERC Proof of Concept Lump Sum Grant 2026 (ERC-2026-PoC), PI Miguel A. Mendez, 18 months. The VLAIO text refers to a PoC application prepared for the 17 September 2026 deadline. [S20, S21]

#### The problem

Digital twins bring predictive models into the operational life of assets, for monitoring, optimisation and control. Their deployment depends on more than model accuracy. In routine operation, a well-tuned controller keeps the system close to its set point, so a twin fitted to such data can reproduce the measurements while key parameters remain undetermined; recording for longer does not change this, only a suitable excitation does. TWINSCOPE targets the missing step: a layer that answers what can be learned, and what excitation would reveal the rest, on the existing configuration and without modifying it.

#### The solution and its architecture

TWINSCOPE brings the RT tools to an existing configuration. The existing controller remains in operation and in charge of the actuators. TWINSCOPE records the controller's reference and commands together with the measurements of the physical system, and identifies the twin from these trajectories (**shadow mode**). This yields a first assessment: which parameters routine operation resolves, and which remain unresolved. Where parameters remain unresolved, it designs an excitation on the twin and applies it through **its only input to the loop: the reference of the existing controller**. The excitation stays within boundaries defined upfront by the facility owner, and the existing controller keeps stabilising the system throughout. The resulting trajectories refine the twin, and the same recorded data train the model-based and model-free RT control laws offline; the improved twin guides the next excitation. This is RT's reciprocal learning carried out without taking the controller out of the loop. The same reference path is the natural route to deploy RT control later.

The proposal's Figure 1 shows the existing framework (physical system, sensors, existing controller, actuators) and the RT module (digital twin, model-based policy, model-free policy and a reference selection block) connected only through the reference.

#### Four developments beyond the current RT framework

1. **Replay identification under existing control.** Each recorded episode is replayed through the twin in two stages: a synchronisation interval aligning the twin's state with the measurements, then a free prediction under the recorded inputs. Parameters are identified on training episodes and checked on validation episodes. The **marginal Fisher information** of each parameter quantifies how strongly the data constrain it; a vanishing value flags an unresolved parameter. The novelty is that the data come from a closed loop in which the existing controller shapes the inputs.
2. **Designed excitation within operating boundaries.** Candidate excitations for the unresolved parameters are evaluated on the twin, and the one maximising information in the least-determined direction is selected (**E-optimal design**). It is expressed as a modulation of the existing reference, constrained by limits on actuation and on measured outputs, with **reference governing** as the preferred method for enforcing them. Designing an excitation is a different problem from deploying RT control, which is left for later.
3. **Reciprocal learning from the replay buffer.** All trajectories, from routine operation and designed excitations, are stored with the system's performance measure. They train the RT control laws offline, whose performance is evaluated virtually against the existing controller.
4. **Generic interfaces.** TWINSCOPE is developed once and reused. A new installation connects through two interfaces only: a **model interface** wrapping the existing model of the asset with its parameters and bounds, and a **signal interface** mapping measurements, commands, reference and performance measure. The target is about two weeks of interface work per new application, an ambition to be measured, not a result.

#### Implementation

Computations run on a workstation. The link with the physical system is a low-cost interface unit (Raspberry Pi class) that acquires the signals, updates the reference at a fixed rate independently of the workstation, checks the operating boundaries on every reference it sends, and logs all signals synchronously for replay. The code and parameters of the existing controller are never modified, and removing the unit restores the original loop. In an industrial setting the same function could run on an edge device or as a function block on the existing programmable logic controller.

#### Positioning against existing offers

| | Control-loop performance assessment (CPA) tools | Digital-twin integrators | Generic digital-twin software | TWINSCOPE |
|---|---|---|---|---|
| Role of the existing configuration | Object of the assessment; controller retuned | Recalibrated for monitoring; controller retuned or replaced for control | Data source; controller retuned or replaced for control | Kept in place; data source and single entry point (reference) |
| Model of the asset | None, or simple loop models | Built during the project | Built by the user | Existing model, identified from operation |
| Identifiability known before integration | No | Only after building the twin | No | Yes, core output |
| Excitation design | Standard tests only | Case by case | No | Designed on the twin, within the owner's boundaries |
| Technology readiness | High, established | High, sector-specific | High, commercial products | Low, developed in the project |

TWINSCOPE fills the gap between assessing installed loops without a model of the asset and building a twin before knowing what it can learn.

#### A tiered assessment service

1. **First tier, low-cost report:** which parameters routine operation resolves; which excitation within the owner's boundaries would resolve the others; a first virtual estimate of what RT control could add. A negative answer is acceptable at this level: it avoids an integration project that would not pay off.
2. **Higher tier, progressive deployment through the same reference path:** shadow mode, then model-based control (for example model predictive control with the identified twin), then hybrid RT control combining model-based and model-free learning. Stability guarantees, robustness and fallback to the unmodified reference belong to this stage. Retuning the existing controller on the identified twin is possible but already covered by CPA and in-house practice.

The energy and aeronautical sectors are the first targets. Beyond commercial value, the approach extracts more from installed assets without replacing hardware, reducing cost and material use.

#### High risk, high gain

- **Closed-loop identifiability.** A feedback controller suppresses informative variations; routine operation may resolve few parameters, and a designed excitation must work while the controller counteracts it.
- **Tight operating boundaries** may leave too little room. TWINSCOPE must then quantify how far they would need relaxing, which is itself a useful answer for the owner.
- **Well-determined is not correct.** With an incomplete model structure, identification can pin down values that compensate for missing physics. The demonstrators therefore include deliberately introduced known changes, such as an added mass.
- **Young experimental evidence.** Experimental applications of RT are recent; partial observation, sensor noise and real-time constraints are still being established.

The gain: a route to digital twins on existing installations through a single, low-intrusion input, and a first contact with a facility that becomes a paid assessment rather than a full integration project. The tiered outcome limits the commercial downside.

#### Demonstrators and validation

Two deliberately different, simple demonstrators, each under a tuned conventional controller, with known models and controller parameters and intuitive dynamics:

- **Scaled wind turbine in a small wind tunnel.** The scenario sentence is still a placeholder in V6 (suggested: rotor-speed control at steady inflow, with speed-reference or tunnel-speed modulations as candidate excitations).
- **Small drone.** Two candidate scenarios, chosen in WP2: (i) routine flight at altitude leaves ground-effect parameters unresolved, and a designed low pass over an obstacle makes them identifiable within clearance and speed limits; (ii) a changed payload, where hovering resolves the mass but not the inertia or centre-of-gravity offset, which a designed manoeuvre does resolve.

**Validation criteria:** (1) from routine operation with the controller active, TWINSCOPE reports the resolved and unresolved parameters expected for the scenario; (2) the designed excitation stays within the boundaries and makes the unresolved parameters identifiable, measured by the increase of their marginal information and the narrowing of the range of equally good values, with recovery of a known change where possible (a lower validation error alone is not accepted as evidence); (3) TWINSCOPE connects through the model and signal interfaces only, without changes to the RT tools, with the effort recorded against the two-week target. As a secondary result, RT control laws trained from the replay buffer are compared virtually with the existing controller.

**Demonstration format:** the facility first runs under its controller while TWINSCOPE identifies the twin in shadow mode, with the performance measure (turbine power, drone tracking error) displayed live; the unresolved parameters are then shown, and visitors choose or approve an excitation within the boundaries (the height of the drone's pass, a step in tunnel speed); the twin's parameters, their uncertainty and the virtual performance of the RT control laws update live. Virtual counterparts of both demonstrators would be published on a dedicated **Reinforcement Twinning website**, where visitors run a scenario, choose an excitation and follow the identification.

The same tools would then be applied to the representative ERC facilities by the doctoral researchers, outside the PoC budget; conversely, the PoC extends RT to closed-loop operation, which benefits the Starting Grant directly.

#### Work plan, milestones and resources

| WP | Content |
|---|---|
| WP1, assessment and deployment layer | T1.1 replay identification under existing control (shadow mode, marginal Fisher information, replay buffer, offline RT training, model interface); T1.2 designed excitation within operating boundaries (E-optimal design, reference governing, signal interface, interface unit) |
| WP2, experimental demonstrators | T2.1 wind turbine; T2.2 drone; each with scenario definition, set-up, controller tuning, connection through the interfaces, tests from routine operation (MS1) and under designed excitation (MS2), and a repeatable internal demonstration |
| WP3, engagement and dissemination | T3.1 structured interviews (M1–M6); T3.2 IPR check before first publication; T3.3 industrial workshop, virtual demonstrators, visits, public events, papers |

| Milestone | Condition | Month |
|---|---|---|
| MS3 | Synthesis of the requirements interviews | M6 |
| MS1-wind, MS1-drone | Replay identification under existing control; resolved and unresolved parameters reported; connection through the interfaces only | M9 |
| MS2-wind, MS2-drone | Designed excitation within the boundaries resolves the flagged parameters; repeatable internal demonstration | M12 |
| MS4 | Virtual demonstrators online | M15 |
| MS5 | One-day industrial workshop at VKI with live demonstrations | M16 |

**Resources** are mainly research time: two post-doctoral researchers (15 person-months in total, each responsible for one demonstrator; WP1 6 PM, WP2 7 PM combined, WP3 2 PM), supported by a test engineer (1 PM), the VKI communication team (0.5 PM) and the PI (0.5 PM). Master students do much of the implementation under the post-docs' supervision. Most demonstrator components already exist, the interface unit uses low-cost components, and industrial hardware is deferred to follow-up projects.

**Team.** **Jan Van den Berghe** (post-doc, VKI; PhD on choking mechanisms in supersonic ejectors; contributed to adjoint-based identification in the original RT work) leads WP1 and the wind-turbine demonstrator. **Alessandro Grava** (post-doc, ULB and VKI; PhD on drone aerodynamics, January 2026; applies RT to micro-drones in cluttered environments) leads the drone demonstrator. The PI sets the technical direction, keeps the PoC separate from the ERC-funded doctoral research, and takes the decisions at M6 (assessment content and boundaries), MS1 (scenario adaptation and drone scenario choice), MS2 (how far to relax boundaries) and at the workshop (follow-up collaborations and spin-off steps).

**Risk mitigation (summary):** insufficient excitation within boundaries is reported as a valid outcome, with boundaries widened on the demonstrators to validate the identification; conservative limits are checked on the interface unit for every reference; known changes test identifiability and model-structure issues; two drone scenarios stay open until WP2; PhD students familiar with RT can take over supervision, and several facilities suit the turbine.

#### Knowledge transfer, IPR and stakeholders

Protectability of the TWINSCOPE workflow is checked before the first publication, and patenting is considered on the basis of the technical and commercial signals; no patent is claimed. The end users are automation engineers in charge of control systems and digital twins (in-house or as consultants) and the facility owners who define operating boundaries. About ten structured interviews early in the project cover which boundaries would be set in practice, which excitations would be acceptable, what an assessment report must contain to support a decision, and the interest in a tiered service. The one-day workshop at VKI, with live demonstrations and discussion of candidate applications on the participants' own installations, is the main occasion to scout follow-up collaborations.

#### Status of the V6 text

V6 still contains drafting notes that would need resolving if it is not the submitted version: the wind-turbine scenario sentence, an internal "TODO" block with notes on a drone trajectory-identification scenario, a placeholder PI paragraph ("to be rewritten in his own voice"), and a budget check against the cost table. Confirm which version was submitted and its evaluation status.

### 7.3. Agentic AI for Reinforcement Twinning: the VLAIO Innovation Mandate

**Identity.** VLAIO Innovation Mandate, spin-off track: *Agentic AI for Reinforcement Twinning* (*Agentic AI voor Reinforcement Twinning*), a 24-month post-doctoral mandate. Academic mentor: Miguel A. Mendez. Industrial mentor: **Alessandro Gambale**, co-founder and CEO of BuildWind SRL (Brussels, founded 2018, a team of six in environmental modelling and simulation for wind comfort, wind loading, air quality and HVAC), formerly a researcher at VKI and the University of Mons and an industrial collaborator at ULB since 2015, who has led Belgian, European and ESA-funded R&D and commercial projects in nine countries. The mandate researcher is not named in the supplied pages; the website lists Jan Van den Berghe's post-doctoral project as "Bringing Reinforcement Twinning to Industry", but the link to the mandate should be confirmed. The application is marked confidential. [S21, S22]

#### Premise

Digital twins now span predictive maintenance, process optimisation, virtual commissioning and advanced control, and major engineering-software and automation companies have built ecosystems around them. In parallel, language models are evolving into agents that retrieve information, write and modify code, run tools and simulations, inspect results and adapt their workflow; investment is moving towards physical engineering (in June 2026, Axios reported that Prometheus, an "artificial general engineer" start-up, had raised $12 billion at a $41 billion valuation). Could an AI agent help construct, adapt and exploit a digital twin as coding agents help develop software? The physical world is less forgiving than software: data are noisy, models uncertain, experiments costly, and poor decisions have economic and safety consequences. What is missing is a mechanism to capture application-specific engineering judgement and reuse it when building a twin for a new system.

A general foundation model already knows what a Kalman filter, a Bayesian optimiser or an MPC is, and can call the software. It does not possess the group's experience of when an approach works, which configurations failed, what numerical evidence justified a decision, how RT operations should be sequenced, or when experience from one application stays valid for another. **The asset is validated engineering decision experience linked to its context, provenance and outcome**, not generic knowledge encoded in an LLM. RT already produces such evidence as a by-product: state-estimation diagnostics, replay errors, identified parameters, validation results, trust levels, virtual evaluations, policy-search histories and failed attempts.

#### Research questions

1. **Representation and transfer of experience:** how to represent problem statements, decisions, outcomes and applicability so that experience can be retrieved, compared and reused with traceable provenance.
2. **Execution and experience acquisition:** how to execute agent-proposed workflows through deterministic tools and turn results into trustworthy experience without letting erroneous results contaminate later advice.
3. **Specialisation and sovereign deployment:** how much adaptation of a general model is needed, and what combination of context, retrieval, reusable skills and adaptation suffices for a self-contained local deployment.
4. **Commercial viability and access:** whether the reduction in engineering effort creates enough value for a Flemish spin-off, which users and applications form the first market, and which delivery model balances capability, cost, support and data sovereignty.

#### Concept: two agents around an engineering memory

A user describes the system, available model and data, objective and constraints. The **advisory agent** turns this into a structured problem specification, retrieves relevant validated experience and proposes an engineering workflow (which RT components, how to configure them, which tests should precede more expensive steps, and why), naming the precedent it relied on and proposing conservative tests or escalating to the engineer when evidence is insufficient. After user confirmation, the **executive agent** runs the workflow through the existing RT software. The foundation model is the orchestration and reasoning layer; state estimation, identification, optimisation, virtual rollouts and control calculations stay in deterministic tools. Execution produces a traceable record checked against algorithmic and application acceptance criteria, and only validated outcomes become reusable experience. The loop is problem specification, retrieval, workflow proposal, execution, validation and experience update, with the user in control of budgets, physical experiments and critical decisions.

The backend distinguishes:

- **Execution records:** what was actually run (actions, configurations, software, model and data versions, intermediate results, diagnostics).
- **Experience records:** the engineering interpretation (why an action was chosen, whether it succeeded, under which conditions the conclusion holds, how strongly it was validated), with provenance links. Failed approaches are kept, because a diagnosed failure is guidance.
- **Application experience** (for instance, the history of an RT development for a particular wind-turbine model) versus **functional experience** (a more abstract lesson about an RT operation, such as when a synchronisation strategy or an identification method works). Deciding when abstraction is justified is a central research challenge. The distinction also keeps confidential client knowledge separate from shareable generic know-how.

#### Objectives and evaluation

Three linked objectives: (i) a structured, traceable memory of algorithmic and application experience with an advisory agent that retrieves precedent and escalates when experience is insufficient; (ii) bounded, traceable execution through deterministic tools, with evaluation and extraction of reusable experience; (iii) the technical configuration for reliable local deployment, and validation of user value, beachhead market, access model and IP strategy for a Flemish spin-off.

| Criterion | Question | Evaluation |
|---|---|---|
| Experience-guided engineering | Does validated RT experience improve engineering decisions? | Blind comparison with expert and documentation-only/generic-AI baselines |
| Transfer to new problems | Can the agent recognise missing precedent, use partial experience and improve after first exposure? | Held-out test: escalation, experience acquisition, later reuse |
| Execution and validation | Can workflows be executed without turning bad results into bad experience? | Workflow reproduction, failure detection and recovery, experience-quality pass rates |
| Engineering effort | Does the system reduce expert work without unacceptable performance loss? | Expert time and interventions, iterations, final technical performance |
| Local deployability | What configuration suffices for reliable local deployment? | Capability versus latency, hardware footprint and adaptation cost |
| Commercial signal | Is there a valuable first problem and a credible route to adoption? | Qualified interviews, external-problem results, willingness to pay, pilot opportunities |

#### Technical strategy

Development starts with a strong hosted foundation model ("such as Claude"), kept fixed so that the contribution of the agent architecture can be measured without the constraints of local deployment. Once retrieval-assisted advice shows a measurable advantage over a generic agent, the framework moves to a local open-weight model, testing independence from a commercial provider and whether structured experience compensates for lower generic capability. Model adaptation is considered only if systematic deficiencies remain after retrieval and scaffolding.

All stages use a common, versioned suite of benchmark cases, each specifying the problem, observations and data, objectives and constraints, admissible actions and tools, and acceptance criteria, with reference solutions and expert trajectories as baselines. The cases vary along three dimensions: **objective complexity** (from monitoring or calibration to hybrid control, testing whether the agent avoids assuming that every problem needs full RT); **model adequacy** (parametric uncertainty versus structural deficiency, where the agent must limit its authority or escalate); and **observability and noise** (from informative to sparse or ambiguous measurements). Held-out tests withhold relevant experience; a final transfer test uses external engineering problems identified during the mandate. Measures cover components (specification, retrieval relevance, tool-call correctness, failure classification, escalation) and engineering outcomes (expert time, interventions, iterations, cost, final performance).

#### Economic strategy

The central hypothesis is that a recurring, costly bottleneck exists in the expert work of configuring, validating and maintaining modelling and control workflows, and that an experience-grounded agent can reduce it enough to create value, and let organisations build their own experience base. At least **15 structured interviews** (about five every six months) with engineers and decision-makers in digital twins, simulation, advanced control and automation start from existing workflows and recurring problems, not from the solution, and identify the user, technical owner and economic buyer. Successive **internal releases** to ML4F colleagues working on physical facilities provide matched, previously unseen problems (avoiding the bias of one person repeating a familiar problem) and add a physical source of experience. At least **two external problems** are evaluated offline, anonymised or synthetic where needed. The MVP is selected from the capabilities that demonstrate value: an advisory product, a bounded executive product or a service-assisted configuration. The beachhead is expected primarily in **energy or aeronautics**.

#### Work plan, milestones and gates

| WP | Content |
|---|---|
| WP0, management and training | Training in agentic AI (agent configuration, retrieval-augmented generation, local LLMs) and business skills; half-yearly progress reports; dissemination of non-confidential results, with activities overlapping the ERC PoC costed and reported separately |
| WP1, product discovery and market analysis | T1.1 interviews (≥15), market and requirements report; T1.2 external problems and pilot opportunities |
| WP2, engineering environment and advisory agent | T2.1 agentic environment; T2.2 reference experience from manually solved benchmark cases (including alternative non-RT approaches, to establish when RT complexity is justified); T2.3 advisory agent with a hosted model |
| WP3, local deployment | T3.1 local open-weight model; T3.2 comparison of local and hosted agents, decision at G1, internal release to ML4F |
| WP4, executive agent | T4.1 sandboxed execution (process isolation, time and memory limits, versioned inputs and outputs, action logging); T4.2 self-assessment and experience extraction with user confirmation and controlled failures; T4.3 bounded autonomous workflows |
| WP5, business plan | After G2: MVP, business model (software versus consultancy), support level, first-customer profile, pricing, IP and licensing, pilots, follow-up funding |

| Item | Description | Month |
|---|---|---|
| TMS1 | Advisory agent operational with hosted model | M6 |
| TMS2 / TD1 / G1 | Advisory agent operational with local model; internal release; is the advisory capability sufficient to extend to execution? | M12 |
| EMS1 / ED1 / G2 | Sufficient commercial potential; market and requirements report; is there a valuable beachhead and credible MVP direction? | M18 |
| TMS3 / TD2 | Controlled closed loop between advisory and executive agents; internal release of the executive agent | M21 |
| EMS2 / ED2 / G3 | MVP identified; preliminary business plan; follow-up exploitation (spin-off) decision | M24 |

Negative or ambiguous results at a gate lead to simplification, reprioritisation or a focused pivot.

#### Risks

Technical: a local model may be insufficient or become obsolete (start hosted, compare, consider alternatives at G2); structured experience may add too little value (evaluate at G1, concentrate on the most promising applications); retrieved experience may be superficially similar but inapplicable (external tests, failure records, user approval before entering trusted memory); the executive agent may confuse software success with engineering success (numerical authority stays in deterministic tools, separate validation, controlled failures); user applications may not fit the validated interfaces (bounded configurations, partnerships rather than expanding into automation engineering). Economic and IP: the value hypothesis may not hold for a sufficiently valuable beachhead (G2 can narrow the scope); data sovereignty may prevent cross-client reuse (client-local memory separated from vendor/global assets, cross-client transfer optional and contract-dependent); local deployment may create excessive support costs (captured in WP1 and the business assessment).

#### Product, market and valorisation

The intended product is an AI platform for building digital twins with RT tools, assisted by the two agents, operating at the slower timescale of engineering and configuration while the twinning modules do the computations. Delivery could be fully local (maximal data governance), cloud-based with stronger external models, or hybrid with redacted context. Users can approve, reject, override or bound a workflow (tools, parameter ranges, computational budget, physical experiments); every action and result remains logged, so **the system retains not only the final model but the engineering path that produced it**. Two knowledge levels: client-local memory (proprietary measurements, models, configurations and experience, kept on the client's infrastructure) and a vendor/global layer (RT software, internally generated and explicitly shareable experience, validation logic). Initial use can stay offline (calibrating a twin from historical data, assessing observability, comparing alternatives) before connection to live data.

The position lies between established platforms (Siemens, Microsoft, Ansys, Dassault Systèmes, AspenTech, ABB, Schneider Electric) and specialised consultancies: selecting, configuring, validating and maintaining adaptive modelling and control workflows for particular physical systems. Differentiation is not an LLM wrapper but the combination of (i) RT algorithms and software; (ii) a provenance-aware experience base; (iii) validation logic separating execution success from engineering validity; (iv) reusable tool interfaces and workflow skills; and (v) continued access to a research environment producing new methods and experimental evidence. The offer is deliberately bounded: it does not replace digital-twin platforms, PLC integrators or consultants. Flanders initiatives such as ICONIC (offshore wind) and SATISFY.AI (automotive) show the regional relevance of combining AI, physics-based modelling and twins.

The envisaged company is initially a small, specialised spin-off providing the platform with onboarding, training and engineering support; the mix of licensing and maintenance, experience-base updates and services is to be validated. Value can compound as validated applications enrich the experience base and new RT research becomes new releases; a locally hosted framework can let one department of a client benefit from another's twinning experience. **IP**: patents are not assumed to be the primary route; protection would combine software licensing and copyright, trade-secret treatment of curated experience and know-how, and confidentiality and data-sharing agreements, formalised with VKI's legal and research-strategy support while preserving ML4F's freedom to continue fundamental research. Publication of methodological findings, including the current RT manuscript, follows after safeguarding relevant foreground IP. [S21]

### 7.4. How the three programmes fit together

The programmes share assets more deeply than their separate texts suggest:

- **The replay buffer and the interfaces.** TWINSCOPE's model and signal interfaces, and its synchronised replay buffer of routine and excited trajectories, are exactly the kind of deterministic tool contracts and execution records that the VLAIO agents would orchestrate and learn from. Each TWINSCOPE assessment would produce application experience (what was resolved, which excitation worked, which boundaries were too tight) and candidate functional experience (when closed-loop replay identification suffices).
- **A plausible combined workflow.** A prospective client provides a low-order model, operating histories and constraints. The advisory agent proposes which states or closures need identification and which diagnostics apply. TWINSCOPE evaluates identifiability from routine operation and the feasibility of an excitation. The results, diagnostics and interpretation feed a controlled experience base, subject to permissions and validation. This scenario is derived from both proposals; it is not an approved milestone or an existing product.
- **Commercial logic.** TWINSCOPE's tiered assessment makes the first engagement cheap and bounded; the agent makes the expert work before and after it more repeatable, and therefore more scalable than bespoke consultancy.
- **Scientific return.** Both feed RE-TWIST: closed-loop identification and experimental design are new scientific problems, and the internal agent releases are tested on the group's own physical facilities.
- **Shared visibility.** Virtual demonstrators on an RT website, the VKI industrial workshop, open days and the group's lecture series serve both proposals and the ERC.

### 7.5. Consistency points to manage

Read side by side, the two proposals and the current situation contain differences worth aligning before any interview, defence or external communication:

1. **What the PoC is.** The VLAIO text describes the PoC as an "experimental demonstration of Reinforcement Twinning up to TRL 3–4" and says it "would experimentally demonstrate RT itself". TWINSCOPE V6 says explicitly that it does *not* aim at the experimental validation of RT itself, which is the object of the ERC doctoral research; its object is the low-intrusion assessment and deployment layer. Use the V6 framing.
2. **Affiliation.** The VLAIO context section presents Mendez as Associate Professor at VKI leading ML4F there. Since October 2026 his main affiliation is SAAS–ULB. Any defence should present the three-institution structure and explain why the spin-off home remains VKI.
3. **Headcount.** The VLAIO text gives 11 PhD and 3 post-doctoral researchers. The current team page shows 9 in-house PhD candidates (plus one in international co-supervision) and 3 post-docs (Section 9).
4. **Spin-off home and IP.** TWINSCOPE speaks of a VKI spin-off; the VLAIO application of a Flemish spin-off supported by VKI's legal and research-management functions. With the main appointment now at ULB and part of the ERC team at SAAS, background-IP ownership for RT (ERC beneficiaries), inventor arrangements between VKI and ULB, and the eligibility conditions of a VLAIO spin-off mandate should be checked.
5. **People and costs.** Van den Berghe and Grava are named on TWINSCOPE; the mandate researcher is not named in the supplied VLAIO pages. If the same people contribute to both, the separation of tasks and costs promised in WP0 (T0.3) must be explicit.
6. **Publication timing.** Both proposals put IP checks before publication; the RT manuscript is already on arXiv (November 2026). Clarify what remains to be protected (the TWINSCOPE workflow, the experience base and tool interfaces) and plan publications from the PoC accordingly.

### 7.6. Indicative timeline

Start dates of the two proposals depend on their outcome and are not known; months are counted from each project's start.

| Period | RE-TWIST (2025–Jan. 2030) | TWINSCOPE (18 months) | VLAIO mandate (24 months) |
|---|---|---|---|
| Months 1–6 | Doctoral validation on ERC facilities continues | Interviews; replay identification under existing control (MS3 at M6) | Agentic environment, reference experience, advisory agent with hosted model (TMS1 at M6); interviews start |
| Months 7–12 | Closed-loop identification feeds back from the PoC | Excitation design; demonstrators built and tested (MS1 at M9, MS2 at M12) | Local model, comparison, internal release (G1 at M12) |
| Months 13–18 | | IPR check, virtual demonstrators (M15), industrial workshop (M16), papers | Executive agent, sandbox; commercial gate (G2 at M18) |
| Months 19–24 | | Follow-up pilots with industry (outside the PoC) | Closed loop between agents (M21); business plan; spin-off decision (G3 at M24) |
| Beyond | Collective twinning, multi-fidelity policy search, embedded RT | RT control deployed through the same reference path, with stability and fallback evidence | Spin-off; MVP tested with first customers and pilots |

### 7.7. What the trajectory means for the group

- **New roles.** The three post-docs form the bridge between doctoral research and deployment: Van den Berghe and Grava on TWINSCOPE, Poletti on VPP control allocation; doctoral researchers become internal users, testers and sources of experience for the agent.
- **New competences.** Identifiability and Fisher information, optimal experimental design under constraints, reference governing, automation interfaces (edge devices, PLC function blocks), customer discovery, agentic AI and local LLM deployment, IP and data governance.
- **SAAS as an asset.** Constrained control and reference governors, fault diagnosis and MPC at SAAS are directly relevant to TWINSCOPE's boundary enforcement and to its monitoring and model-based control tiers.
- **Teaching.** The Flow Control lecture series and the course *Digital Twinning, Data Assimilation and Control* can carry closed-loop identification and experimental design; the RT website's virtual demonstrators could double as teaching tools.
- **Scientific independence.** Both proposals insist on preserving freedom to publish and to continue fundamental research. The breadth of Sections 3 and 5 is what makes the translation agenda credible; it should not be reduced to it.

## 8. Experimental platforms, implementation and research maturity

A major strength of ML4F is the link between mathematical and software developments and experimental fluid mechanics. The documentation identifies wind-tunnel configurations, scaled turbine models, propeller-characterisation benches, drone experiments, sloshing platforms, cryogenic tanks, optical velocimetry, and liquid-film and wetting facilities (including AMELIE at VKI). VKI reports more than 50 experimental facilities and wind tunnels. A complete current inventory, hardware specifications and access agreements are not in the available materials.

Levels of evidence should be kept distinct:

- **Published experimental research:** ensemble PTV of an underwater jet; wind-tunnel turbine identification; sloshing regime maps; cryogenic pressure-drop and microgravity sloshing experiments; coating-film dynamics.
- **Published numerical or synthetic validation:** model-free turbine control in BEM; sparse blade-deflection reconstruction; hypersonic surrogates; flapping-wing ROMs; RL control of 3D liquid-metal coating.
- **Experimental proofs of concept of RT:** multirotor attitude control (conference, 2025); flapping-wing drones (under review).
- **Reproducible methodological demonstrations:** the 2026 RT and control chapters' tutorials.
- **Ongoing demonstrators:** floating wind, variable-pitch propulsion and drones, sloshing, cryogenic control, the ship example. The existence of a facility does not mean a full RT architecture has been integrated and validated on it.
- **Proposed deployment architecture:** TWINSCOPE's interface unit and demonstrators, the VLAIO agents. These are proposals, distinct from demonstrated industrial systems.

The technical implementation envisaged combines data acquisition, embedded sensing and actuation, real-time communication and a reduced model, on embedded or external computers depending on latency. Teaching material includes Arduino, Raspberry Pi and ESP32 examples; TWINSCOPE's Raspberry-Pi-class interface unit and its industrial counterpart (edge device or PLC function block) are the first explicit deployment hardware choices.

## 9. Team (December 2026)

Sources: the Projects/Team page of mendezma.com (13 December 2026), the CV of October 2026 (Table 1) and the December 2026 group presentation. Researchers may change role or affiliation; confirm before quoting a headcount externally. [S22, S23, S25]

### 9.1. In numbers

| Role | Number | Note |
|---|---|---|
| Faculty | 1 | M. A. Mendez |
| Post-doctoral researchers | 3 | Grava, Poletti, Van den Berghe |
| In-house PhD candidates | 9 | Three at SAAS (Randino, De Maria, Lecomte) |
| PhD in international co-supervision | 1 | Grasev (University of Defence, Brno) |
| Completed PhD theses | 7 | 2023–2025 defences |
| Research Master students (current) | 4 | 26 supervised in the last five years |
| Visiting PhDs (2023–2026) | 11 | CV list; 9 shown for 2024/2025 in the presentation |
| MSc theses, internships, STP | 100+ | "+20 internships and MSc theses" on the December team slide; about 70 STP projects listed on the website since 2014 |

*Reconciliation needed:* the CV text says "11 PhD students (8 as PI and 3 in international co-supervision)", but its Table 1 lists 10 current students; the website lists 9 PhD candidates and places Grasev among visiting PhDs. Decide which count and which category (in-house, co-supervised, visiting) to use for Grasev, Schena (VUB) and Zucchelli (ISAE-SUPAERO).

### 9.2. Post-doctoral researchers

- **Alessandro Grava** (2026–), VKI and ULB (SAAS), ERC. Aerodynamics and reduced-order modelling of variable-pitch propellers; RT for micro-drones in cluttered environments. PhD (January 2026) on drone aerodynamics under challenging conditions. Proposed lead of the TWINSCOPE drone demonstrator.
- **Romain Poletti** (2026–), VKI, ERC. Digital twinning and reinforcement learning for optimal control allocation of variable-pitch propellers. PhD at Ghent University (2019–2024, with J. Degroote, FWO) on bio-inspired wings, the deformable overset method and machine learning.
- **Jan Van den Berghe** (2026–), VKI. "Bringing Reinforcement Twinning to Industry". PhD at UCLouvain (with Y. Bartosiewicz, FRIA) on choking mechanisms in supersonic ejectors (*JFM*, 2026); contributed adjoint-based identification to the original RT work. Proposed lead of TWINSCOPE WP1 and the wind-turbine demonstrator. *(The website gives his PhD as 2021–2025; TWINSCOPE says it was completed in March 2026.)*

### 9.3. PhD candidates

| Name | Institution | Co-supervisor | Funding | Year (CV, Oct. 2026) | Topic |
|---|---|---|---|---|---|
| Lorenzo Schena | VUB | J. Helsen | FWO | 5th | Wind turbine control using machine learning; sparse sensing; co-author of RT |
| Manuel Ratz | ULB | A. Parente | FRIA/ERC | 4th | URANS data assimilation for 3D velocimetry, low-Reynolds propellers; meshless statistics and decompositions |
| Damien Rigutto | ULB | B. Scheid | FRIA/AM | 4th | Origin and control of localised defects in inertial wetting and dip coating |
| Umberto Zucchelli | ISAE-SUPAERO | F. Sanfedino, A. Urbano | ESA | 4th | Modelling and control of sloshing for new-generation space missions; sloshing–flexible spacecraft coupling |
| Francisco Monteiro | UC3M | – | ERC and VLAIO structural funds | 3rd | Digital twinning and control for the thermal management of cryogenic tanks; sloshing regime maps |
| Samuel Ahizi | UC3M | – | ERC and VLAIO structural funds | 3rd | Meshless CFD and reduced-order modelling of cryogenic sloshing in conformal tanks for hydrogen aviation; real-time identification of heat and mass transfer |
| Sebastiano Randino | ULB (SAAS) | E. Garone | FRIA/ERC | 3rd | Reinforcement Twinning of floating wind turbines; nonlinear identification of waked turbines |
| David Grasev | University of Defence (Brno) | J. Hnidka | ERC/UoD | 3rd | Nonlinear identification of variable-pitch propellers (Wiener models); international co-supervision |
| Tommaso De Maria | ULB (SAAS) | E. Garone | ERC | 2nd | Adaptive control of sloshing with semi-active baffles and RT |
| Yannick Lecomte | ULB (SAAS) | E. Garone | ERC | 2nd | RT for real-time control of variable-pitch quadcopter propulsion; Bayesian RT |

### 9.4. Completed PhD theses and former members

- **Pedro Marques**, ULB (2021–2025, with B. Scheid and A. Simonini; FRIA/ESA and industrial projects). Thermo-fluid dynamics of cryogenic liquid storage. **Defended and has left the group**; joint papers continue (*Int. J. Heat Mass Transfer*, 2026; under review at *Energy*).
- **Jan Van den Berghe**, UCLouvain (with Y. Bartosiewicz). Now post-doc.
- **Romain Poletti**, Ghent University (2019–2024). Now post-doc.
- **Fabio Pino**, ULB (2019–2024, with B. Scheid). Feedback control of liquid-metal coating.
- **David Barreiro-Villaverde**, University of A Coruña (2019–2023, with A. Gosset). Gas–liquid flows in galvanisation; later a post-doc in the group, now a former member.
- **Matilde Fiore**, UCLouvain (2019–2023, with L. Koloszar and Y. Bartosiewicz). Thermal turbulence modelling for low-Prandtl flows.
- **Domenico Fiorini**, KU Leuven (2019–2023, with D. Seveno and J. Steelant). Non-isothermal sloshing.

### 9.5. Visiting PhDs (2023–2026)

L. Kyriakidis (DLR), T. Werner (TU Darmstadt), D. Gligor (UPM), I. Tirelli (UC3M), E. Saccaggi (Politecnico di Torino), J. Wang (Monash University), D. Grasev (University of Defence), M. Belda (Czech Technical University), Z. Hoffman (RMIT, Australia), A. Pinardi (Politecnico di Milano) and T. Giammaidoni (University of Perugia), according to the CV; the website also lists D. Carbarano (La Sapienza). Several visits produced joint papers (Tirelli, Kyriakidis, Belda, Saccaggi).

### 9.6. Research Master students

Current (2025–2026): O. Marechal (control and RT of floating wind turbines under pitch and roll motion), K. Bukowski (data-driven modelling and state estimation of sloshing from sparse measurements), D. Reviglio (surface roughness, wetting failure and air entrainment in the inertial regime), A. Colonval (real-time data-driven modelling of floating wind turbines). Several current PhD candidates started as Research Master students in the group (Schena, Ratz, Rigutto, Monteiro, Zucchelli, Ahizi, Randino, De Maria, Lecomte).

### 9.7. Collaboration network

In Belgium: E. Garone, A. Parente and B. Scheid (ULB); Y. Bartosiewicz (UCLouvain); J. Degroote (Ghent University); J. Helsen (VUB); D. Seveno and R. Vetrano (KU Leuven); J. Steelant (KU Leuven/ESA). Abroad, besides UC3M (S. Discetti, A. Ianiro), the CV lists links with Universidade da Coruña, Politecnico di Torino, TU Delft, NTUA, ISAE-SUPAERO, UPM, University of Split, CNRS–LISN, University of Defence, University of Washington, Shenzhen University, UNICUSANO, Roma Tre, Imperial College London, ENSTA Paris, Sorbonne University, DLR, Stanford University, Institut P', University of Tennessee and NASA Ames. These combine student mobility, co-supervision, papers, seminars, committees and proposals; they are not necessarily active contracts. On the industrial side, the VLAIO mandate brings BuildWind (A. Gambale) as industrial mentor. [S23]

## 10. Research output and funding

**Output (CV, October 2026; website, December 2026):** 69 published journal papers, 6 under review, 110 conference contributions, 10 book chapters and 2 edited books (*Data-Driven Fluid Mechanics*, Cambridge University Press, 2023; *Machine Learning for Fluid Dynamics*, eds. Mendez and Parente, VKI, November 2025). **Impact (Google Scholar, November 2026):** 2,046 citations (1,825 since 2021), h-index 25, i10-index 44. These are Mendez's individual figures, not an audited group count.

**Selected 2026 journal papers:** *JFM* (ejector choking), *Physical Review Fluids* (sloshing regime maps; RL control of 3D liquid-metal coating; meshless super-resolution), *Data-Centric Engineering* (waked-turbine identification), *Journal of Sound and Vibration* (blade-deflection estimation), *Int. J. Heat Mass Transfer* (three papers on cryogenic storage), *Experiments in Fluids* (adaptive-RBF statistics), *Computers & Fluids* (meshless decompositions), *Ocean Engineering* (ship wind loads), *OpenFOAM Journal* (flapping-wing flight).

**Under review (December 2026):** the RT paper (*CMAME*); RT for flapping-wing drones (*Data-Centric Engineering*); fast spectral mPOD (*Computer Physics Communications*); physics-integrated neural networks for cryogenic storage (*Energy*); sloshing–flexible spacecraft FSI (*Aerospace Science and Technology*); accelerating and decelerating propeller in hover (*Aerospace Science and Technology*).

**Funding, by date of the snapshot:**

- *CV, October 2026 (last five years):* about €3.1 million as PI (including the €1.5 million ERC Starting Grant) and about €3.4 million as collaborator on specific work packages.
- *Group presentation, status May 2026:* about €5.7 million cumulative participation; about €2.8 million active portfolio; 9 ongoing projects including the ERC; 20+ completed projects (ESA, EU, VLAIO, industry); 4 proposals under evaluation (about €1.4 million).
- *Split by source, status November 2025 (€ million):* PhD fellowships 1.65 (7 FRIA, 3 FWO); ERC 1.5; VLAIO, ESA and EU 0.6; VKI lecture series 0.55; industry and others 0.5.
- *Team page:* about 70% competitive public funding (Belgian, European, ERC) and 30% direct industrial collaboration.

The figures come from different dates and definitions and should not be added together. The full project-by-project funding annex is not in the available record.

## 11. Education, software and knowledge transfer

### 11.1. Teaching across three institutions

At VKI, Mendez leads the Data-Driven Fluid Mechanics specialisation of the Research Master (60 ECTS, Master-after-Master, in English). At ULB he teaches signal processing and data-driven engineering; at UC3M he gives yearly doctoral mini-courses on data assimilation, digital twinning and control. Courses listed in the October 2026 CV:

| Course | Institution | Volume |
|---|---|---|
| Fundamentals of Fluid Dynamics | VKI | 22 h / 2.5 ECTS |
| Signal Processing, Module II | VKI | 12 h / 1.5 ECTS |
| Introduction to Measurement Techniques | VKI | 25% of the course |
| Tools for Scientific Computing | VKI | 12 h / 1 ECTS |
| Data-Driven Modal Analysis | VKI | 12 h / 1 ECTS |
| Machine Learning for Fluid Dynamics I | VKI | 12 h / 1 ECTS |
| Machine Learning for Fluid Dynamics II | VKI | 24 h / 2 ECTS |
| Digital Twinning, Data Assimilation and Control | VKI | 18 h / 2 ECTS |
| Hands-on Machine Learning for Fluid Dynamics | VKI | 32 h / 3 ECTS |
| Data-Driven Engineering (MECAH419) | ULB | 10 h |

The pedagogy blends derivations, live coding, laboratory sessions and open-ended projects, and explicitly bridges data-driven modelling to instrumentation and closed-loop use on real systems.

### 11.2. Lecture series and books

Hands-on Machine Learning for Fluid Dynamics (yearly since 2021, more than 700 participants); Data-Driven Fluid Mechanics (2020, more than 230; notes published by Cambridge University Press); Machine Learning for Fluid Dynamics (2024, more than 300; notes published by VKI); PIV/LPT (2021, 2024); and **Flow Control (inaugural edition, 2026)**, co-directed with S. Discetti, whose companion volume *Flow Control* (VKI, 2026) contains the chapters *From Optimization to Learning* and *Reinforcement Twinning*. The Carlomagno Award lecture, *Beyond the Grid: Meshless Analysis and Modeling of Lagrangian Flow Data*, is scheduled for ISFV22 in Madrid, July 2027. [S23]

### 11.3. Open-source software

- **MODULO** (MODal mUltiscale pOd): modal decomposition and data-driven reduced representations; *SoftwareX* (2020) and *JOSS* (2024). https://github.com/mendezVKI/MODULO
- **SPICY** (meshlesS Pressure from Image veloCimetrY): physics-constrained RBF regression, meshless reconstruction and pressure recovery. https://github.com/mendezVKI/SPICY_VKI
- **BLEW:** integral thin-film and jet-wiping models; distribution and licence not checked.
- **RT software:** the VLAIO text describes the group as "centralising" its RT software and workflows in a modular effort. Which modules stay open, which are licensed and which remain confidential engineering experience needs explicit decisions and institutional approval; the open-source record of MODULO and SPICY does not imply that new RT code will share their licence. [S8–S10, S21]

## 12. Spin-off and long-term strategy

### 12.1. The commercial proposition

Earlier discussions explored a VKI spin-off providing twinning services: studying an asset, selecting a hybrid model, using existing sensors or proposing instrumentation, and supplying software for monitoring and possibly adaptive control. The 2026 proposals sharpen this into two concrete entry points: **a low-cost identifiability and excitation assessment on an existing installation** (TWINSCOPE) and **an experience-grounded engineering agent that makes RT workflows repeatable** (VLAIO). The position lies between software platforms and bespoke consultancy: reusable scientific tools complemented by reusable engineering judgement. Its durability depends on customer discovery and on demonstrated performance against alternatives, including rapidly improving generic AI tools. Initial markets are expected in energy and aeronautics, but the best scientific application is not necessarily the best entry market; a small, well-defined first problem is more credible than a platform claiming every sector.

### 12.2. Benefits and conditions for the institutions

For VKI, a spin-off can translate research into continued industrial use: new collaborations and research questions, visible demonstrations, follow-on contract research, career paths for trained researchers, a possible return through licensing or equity, and reputation in scientific machine learning and digital twinning. These are prospective benefits, not revenues. Safeguards are needed: transparent IP ownership and licensing between VKI, ULB and the inventors (more pressing now that the main appointment is at ULB); clear arrangements for facilities and researcher time; protection of client data; publication freedom and academic independence; conflict-of-interest management; separation of commercial and grant-funded activities; and governance compatible with VKI's mission. No equity allocation, institutional approval, patent or legal structure is assumed here.

### 12.3. A research agenda beyond the ERC

The ERC is a catalyst, not an endpoint. At ULB, SAAS's strengths in control, estimation, optimisation and dynamical systems can strengthen theory; VKI contributes physical validation, infrastructure, industrial links and international recruitment; UC3M contributes experimental aerodynamics. Funding routes envisaged include FNRS, Innoviris, regional and international instruments. Open scientific questions: robust learning under partial observation; physically constrained online identification; separating parameter error from structural model inadequacy; **identifiability and informative experimentation under closed-loop control and operating constraints**; uncertainty-aware arbitration between model-based and model-free methods; multi-fidelity policy search; collective learning across assets; safe deployment through reference paths with fallback; and, with agentic AI, whether domain-specific engineering knowledge can be formalised, validated and reused without losing its context or overstating its generality.

## 13. Positioning and credible communication

**One sentence:** *ML4F develops physics-based and data-driven methods for understanding, modelling, observing and controlling fluid and thermal systems, and brings them to real installations through adaptive digital twins.*

**Affiliation line:** "ML4F is a joint research group of SAAS (Université libre de Bruxelles), the von Karman Institute for Fluid Dynamics and Universidad Carlos III de Madrid, led by Miguel A. Mendez." Avoid implying a new legal entity or joint appointments beyond the known ones.

**Event title:** *Machine Learning and Digital Twinning for Fluid Systems: From Modelling to Control*, or, for industrial audiences, *From Modelling to Control to Deployment*.

**Tailoring without changing identity:** a diagnostics proposal foregrounds PIV/PTV, RBF regression and modal analysis; a turbulence proposal, invariants and multi-fidelity closures; a wind-energy proposal, identification, sparse sensing and floating-turbine control; a cryogenics proposal, transfer phenomena, experiments and thermodynamic control; a control or systems proposal (now natural at SAAS), RT, identifiability and experimental design; a digital-twin or AI proposal, hybrid models, reciprocal learning, the assessment layer and the experience-grounded agent, backed by the group's scientific breadth rather than by generic AI rhetoric.

**For industrial audiences:** model reliability outside nominal conditions; what can be learned from existing operation; compatibility with existing controllers and infrastructure; a bounded first engagement (the assessment); the expert effort needed to reach useful results.

**Avoid:** saying that all demonstrators already have complete autonomous twins or validated RT controllers; presenting the PoC as an experimental validation of RT; presenting either proposal as funded, patented or industrially certified without confirmation; adding figures from different dates.

## 14. Open points and verification priorities

1. **Proposal status:** confirm the submitted TWINSCOPE version (V6 still has drafting notes), its evaluation calendar, and the VLAIO evaluation and defence date.
2. **Mandate researcher:** confirm who holds the VLAIO mandate and how it relates to Van den Berghe's "Bringing RT to Industry" post-doc.
3. **Messaging alignment:** prepare a version of the VLAIO description of the PoC consistent with V6 for the defence (Section 7.5).
4. **IP and spin-off home:** RT background IP, VKI–ULB arrangements after October 2026, eligibility conditions.
5. **ERC dates:** confirm the RE-TWIST start date (2025) and the allocation between VKI and ULB.
6. **Headcount:** reconcile 9/10/11 PhDs and the category of Grasev, Schena and Zucchelli.
7. **Van den Berghe's PhD date:** 2025 (website) or March 2026 (TWINSCOPE).
8. **Ship demonstrator:** model, sensors, actuators, and whether closed-loop control has been shown.
9. **Facilities inventory** for the demonstrators named in Section 8.

**Website to-dos found while preparing this revision (Projects/Team page):**

- Add Z. Hoffman (RMIT), A. Pinardi (PoliMi) and T. Giammaidoni (Perugia) to the visiting PhDs, as in the CV.
- Harmonise spellings: "Zuchelli" (PhD list) and "Zucchelli" (RM list and CV); "Lecompte" (RM list) and "Lecomte" (PhD list and CV); "Jan van Den Berghe" and "Van den Berghe".
- Fix "PhD Thesis at at Université libre de Bruxelles" (De Maria) and add E. Garone as his co-supervisor, as in the CV.
- Decide whether Grasev appears as a visiting PhD or as a PhD in co-supervision, consistently with the CV.

**CV to-do:** the VKI edited book is titled *Machine Learning for Fluid Dynamics* under Edited Books but *Machine Learning for Fluid Mechanics* in the Book Chapters entries; the CV also still counts 4 papers under review, against 6 on the website.

## 15. Source guide and limits

**Academic files and papers.** S1 CV in the ULB application file (`2_CVI.pdf`); S2 Report on Previous and Ongoing Research Activities (`3_RAC.pdf`); S3 Research Project (`5_PRE.pdf`); S4 Teaching Dossier and Five-Year Plan (`4_PES.pdf`); S5 *Fundamentals of Regression* (arXiv:2512.01920); S6 *Learning with Physics Constraints* (arXiv:2512.00104); S7 *From Optimization to Learning* (2026 chapter); S8 modal analysis and MODULO publications (SoftwareX 2020, DOI 10.1016/j.softx.2020.100622; JOSS 2024, DOI 10.21105/joss.06753); S9 Sperotto, Pieraccini and Mendez, arXiv:2112.12752; S10 Ratz and Mendez, arXiv:2403.11828; S11 Schena et al., arXiv:2504.08505 (*J. Sound Vib.*, 2026); S12 Schena et al., *J. Comput. Sci.* 82 (2024) 102421, DOI 10.1016/j.jocs.2024.102421; S13 *Reinforcement Twinning: Towards a Bidirectional Learning Framework* (2026 chapter); S14 Schena et al., ECCOMAS 2022, arXiv:2207.06206; S15 Randino et al., arXiv:2510.07336 (*Data-Centric Eng.*, 2026); S16 Calado et al., arXiv:2212.09464; S17 Fiore et al., arXiv:2409.03395; S18 Dominique et al., arXiv:2201.03262; S19 Gkimisis et al., arXiv:2208.06240.

**Proposals.** S20 ERC-2026-PoC Part B, *TWINSCOPE*, V6 (`Tpl_Applicatio Form (Part B) (HE-ERC-PoC) V6.pdf`), 11 pages, including drafting notes. S21 VLAIO Innovation Mandate spin-off application, *Agentic AI for Reinforcement Twinning* (`VLAIO_IM_submission.pdf`), 26 pages, confidential.

**Added in this revision.** S22 mendezma.com as of 13 December 2026: Home & News, CV and Bio, Projects/Team, Publications, Teaching and Events pages. S23 M. A. Mendez, CV, October 2026 (`CV_Mendez_October_2026.pdf`, website downloads). S24 Mendez, Schena, Poletti, Lecomte, Randino and Van den Berghe, *Reinforcement Twinning via Twin-Calibrated Bayesian Policy Search and Replay-Driven Identification*, arXiv:2611.03540, submitted to *CMAME* (as listed on the website). S25 ML4F group presentation for SAAS, December 2026 (team composition and funding slides).

**Project discussions.** D1 RT for UAVs (June 2026); D2 presentations and talk abstracts, including the ship example; D3 VLAIO strategy, engineering memory, benchmarking and spin-off (June–December 2026); D4 website, CV, SAAS website and presentation updates (November–December 2026).

**Limits.** This dossier synthesises the documents and conversations available to it; it cannot guarantee that every file or discussion has been recovered, and it is not an independent audit of publications, funding, appointments or personnel. Award status, IP rights, institutional agreements and company decisions must be confirmed from authoritative records.

**Confidentiality.** The VLAIO application is confidential and the TWINSCOPE proposal is unpublished. This is an internal working document: remove proposal content, individual details and unapproved commercial plans before external distribution or upload to third-party services.
