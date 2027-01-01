## Fix: crew portrait cleanup on exit

Quitting KSP after returning from IVA could trigger a `NullReferenceException` in `ReleasePortraitCrewPose`. Unity could destroy the portrait object before ShineFix finished cleaning up the scene.

ShineFix now checks that the object still exists before disabling or destroying it. It releases the visual resources even if the object is already gone. Repeated cleanup is safe.

## Update

Replace `GameData/000_ShineFixDynamic` with the folder from the release ZIP. No changes to FreeIVA or its settings are required.
