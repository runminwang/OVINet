# OVINet
An Owl-Vision-Inspired Network for Camouflaged Object Detection

Camouflaged Object Detection (COD) aims to identify targets that closely resemble the background in terms of color, texture, shape, and other visual properties. However, existing methods struggle to address the background's complexity, the inherent ambiguity of camouflaged objects, and their low contrast with the surroundings. In fact, owl species can accurately capture prey in low contrast environments during the night. Inspired by their distinctive retinal structure, we propose an Owl-Vision-Inspired Network (OVINet), which effectively addresses the aforementioned challenges by simulating their visual processing mechanisms. Specifically, to imitate the owl's superior light-sensing ability, we propose the HVIC color space, an extension of the HSV color space, which provides OVINet with light sensitivity information as an auxiliary feature. Additionally, to fully replicate the owl's visual signal processing, we propose the Photoreceptor Encoder, the Neural Signal Processor, and the Central Guidance Decoder. Extensive experiments on four widely used datasets demonstrate that OVINet outperforms 29 state-of-the-art methods, and it achieves the best performance on 13 out of 16 metrics and ranks second on the remaining three. In addition, OVINet also demonstrates strong cross-domain generalization in concealed crop detection, camouflaged plant detection, salient object detection, and polyp segmentation.

The code will be released after the paper accepted


