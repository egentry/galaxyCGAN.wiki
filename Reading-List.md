# Data Augmentation GANs
* [Learning from Simulated and Unsupervised Images through Adversarial Training (Dec 2016)](https://arxiv.org/abs/1612.07828)
  * the first instance of Data Augmentation GANs that I know of. 
  * By a team at Apple, and the main focus sounds quite similar to a FaceID feature (or for [accessibility](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/01/gazespeak-1.pdf) which I hadn't known of before) 
* [Enabling Dark Energy Science with Deep Generative Models of Galaxy Images (Sept 2016)](https://arxiv.org/abs/1609.05796)
  * Not quite data augmentation, but close enough. A great combination of a CS/ML expert and an astronomy weak lensing expert
  * Lots of practical advice for dealing with astronomy images (e.g. "it's hard to generate good-enough images using a continuous conditional variable -- instead you want to use a different adversary" to paraphase).
   * This is why I bin my conditional inputs. If I had more time, I'd also try replacing the discriminator in the GAN with a predictor of the conditional value, as they do in the paper.

* [Data Augmentation Generative Adversarial Networks (Nov 2017)](https://arxiv.org/abs/1711.04340)
  * Pretty clear from the name.
  * _Seems_ to clearly show that DA GANs can give better results for vanilla classification
  * Has some more advanced, extended applications of DA GANs, but I don't know enough about things like "Matching Networks" to really make any sense of the results.

* [Data Augmentation in Emotion Classification Using Generative Adversarial Networks
 (Nov 2017)](https://arxiv.org/abs/1711.00648)
  * I haven't check it out yet, but it sounds relevant.


# Training GANs
 * [Deconvolution and Checkerboard Artifacts (Oct 2017)](https://distill.pub/2016/deconv-checkerboard/)
   * Why I don't use deconvolution layers in my generator anymore. I got _real bad_ checkerboard artifacts.
 * [Improved Techniques for Training GANs (June 2016)](https://arxiv.org/pdf/1606.03498.pdf)
   * Check out it's "minibatch discrimation" section (3.2)
   * I haven't read it, but saw it cited
 * [NIPS 2016 Tutorial: Generative Adversarial Networks](https://arxiv.org/abs/1701.00160)
   * A pretty thorough description of GANs by Ian Goodfellow

# Data Augmentation, more generally
 * [ImageNet Classification with Deep Convolutional
Neural Networks (2012)](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)
   * Section 4.1 gives a simple explanation of traditional data augmentation
 * [`keras` documentation for `ImageDataGenerator`](https://keras.io/preprocessing/image/)
   * An okay out-of-the-box implementation of traditional data augmentation.