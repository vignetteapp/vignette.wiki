If you are looking forward to using your Live2D model for Holotrack, there is a lot of considerations before it works on the program. We have spent a great deal of research on how these models are usually done, so we would narrow it down to these considerations:


## Holotrack only takes in standard parameter names

As we use the standard parameters defined in Cubism SDK 3.0 and above. Your model must use these parameter names otherwise, the parameters will not be tracked and your model will not reflect the tracking data.

## Unofficial extensions to models are unsupported

Some programs like VTube Studio or FaceRig introduces non-standard extensions to add more functionality to the model and allow them to be bound to hotkeys and such. We do not support such unofficial extensions - you will be restricted to what the Cubism SDK offers.

## Motions should be built in 

Programs like VTube studio do not map custom animations or motions in the model, however, we would like to prevent supporting such case as pointed in Consideration #2. 

As much as possible, if you want your motions, bake it to your model as per standard Cubism model creation standard.



We will try to update this list if we find any other features Live2D artists use that are not official. For now, we would like to remind you we support the Cubism SDK standard **strictly**. These considerations have been placed to remind you of what works and what doesn't.

