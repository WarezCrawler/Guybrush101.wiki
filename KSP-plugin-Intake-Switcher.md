# KSP plugin Intake switcher

This is a plugin for Kerbal Space Program version 1.1.
The purpose is to introduce an alternative to adding multiple resources to an intake to support ex. IntakeAtm on alternative engines, which can run on ex. Duna.
This should supplement the core feature of engine switching very nicely.

###Features:
- Switching of settings in "ModuleResourceIntake"
- Switch intake resource (resourceName)

###Features to come:
- checkForOxygen
- area
- intakeSpeed
- intakeTransformName
- machCurve

	`MODULE
	{
	name = GTI_IntakeSwitch

	availableInFlight = true
	availableInEditor = true

	resourceNames = IntakeAir;IntakeAtm
	areas = 0.0061; 0.0061
	intakeSpeeds = 12; 12
	intakeTransformNames = Intake, Intake
	machCurves = 0 0.9 0 0;1 1 0 0;1.5 0.95 -0.1608955 -0.1608955;3 0.6 -0.4034287 -0.4034287;5 0.01 0 0|0 0.9 0 0;1 1 0 0;1.5 0.95 -0.1608955 -0.1608955;3 0.6 -0.4034287 -0.4034287;5 0.01 0 0
	}`