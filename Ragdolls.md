This document describes the current workflow for ragdolling a character asset.
Steps:
* Create a new (temporary scene)
* Place an instance of the character prefab (T-posed characters work best)
* Select that instance and choose "GameObject->3D Object->Ragdoll..."
* Fill in all the bones and hit "Create"
* In the hierarchy for all the bones that you entered in the previous ragdoll creation dialog
    *    Turn on "Is Kinematic" in the RigidBody component
    *    If it is a non-leaf bone also turn on "Enable projection" in the "Character Joint" component
* Chooes "GameObject->Apply changes to prefab"
* Close and discard the temporary scene
* You can now use the ragdolled character