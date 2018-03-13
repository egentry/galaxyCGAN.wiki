Things that need to be done for the presentation:
* Diagram the overall design (how the networks connect to each other)
* Diagram the architecture within each network (e.g. conv layer -> lrelu -> batch norm -> ... )
* Create a 1-2 slide summary of how well the classifier performs. We need 2 version of this: one trained on real images, one trained on GAN-generated images.
* Create a new test that starts training the classifier with GAN-generated images, but then switches to real images for the last ~10-25% of training. Compare its results to the networks trained only on real images and only on GAN-generated images.