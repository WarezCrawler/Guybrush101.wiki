# KSP plugin GTI Multi Mode Engines FX

The purpose is to introduce a Multi Mode Engine module, which can handle more than two configurations.

###Features:
- GTI Multi Mode Engines
- Select which engine ID to affect
- Availability (Flight, Editor)
- Propellants, Ratios, IgnoreForISP, DrawGauge etc. is set up like stock through the alternative ModuleEngineFX modules
- Custom naming of Engine configuration
- Set Engine Type [LiquidFuel, Nuclear, SolidBooster, Turbine, MonoProp, ScramJet, Electric, Generic, Piston]
- Thrust
- Heat production
- Curves: atmosphereCurve, velCurve, atmCurve


CFG Example: Four engine modes, all available in flight

	`MODULE
	{
		name = GTI_MultiModeEngine
		engineID = AirBreathing;AtmBreathing;ClosedCycle;ClosedCycleDarkGoo
		GUIengineID = Air Breathing;Atmosphere Breathing;Rocket;Dark Goo Fusion
		
		availableInFlight = true
		availableInEditor = true
		
		debugMode = false
	}`
