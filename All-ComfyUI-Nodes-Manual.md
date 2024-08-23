> latest updated in 1.3.0. If any info is out of date please submit a [issue](https://github.com/zombieyang/sd-ppp/issues)

## All SD-PPP related node

## Get Image From Photoshop
<img src="https://github.com/user-attachments/assets/c32715bd-5990-48b7-90b8-06c88708a747" width=400 />

#### input 
* `document`: select the Photoshop document (Untitled-1.psd etc.) for getting via this widget. If `layer_or_group` or `bound` is linked, the document of the layer will be used and this widget will no longer interactive
* `layer_or_group`: select the Photoshop layer via this widget. It will no longer selectable in the node when `layer_or_group` is linked.
* `bound`: select the image boundary for getting. It will no longer selectable in the node when `bound` is linked.

#### output
* `rgb_out`: the image got from PS without alpha. Link it to vae encode.
* `alpha_out`: the alpha channel of the image. It can be useful for `Join Image with Alpha`, or for inpaint/outpaint with `InvertMask` 

#### potential error
* document not found
* layer not found

## Send images to Photoshop
<img src="https://github.com/user-attachments/assets/9aec7ed5-3a72-48f8-bcf8-860fdff2db9b" width=400 />

#### input 
* `image`: The input image. It could be a batch of image.
* `document`: select the Photoshop document (Untitled-1.psd etc.) for sending via this widget. If `layer_or_group` or `bound` is linked, the document of the layer will be used and this widget will no longer interactive
* `layer_or_group`: select the Photoshop layer via this widget. It will no longer selectable in the node when `layer_or_group` is linked
* `bound`: select the image boundary for sending. It will no longer selectable in the node when `bound` is linked

#### potential error
* layer not found

## Get Text From Photoshop
<img src="https://github.com/user-attachments/assets/5e0cec04-8d92-45f5-aff8-8e376dd56bef" width=400 />

#### input 
* `document`: select the Photoshop document (Untitled-1.psd etc.) for getting via this widget. If `layer_or_group` or `bound` is linked, the document of the layer will be used and this widget will no longer interactive
* `layer_or_group`: select the Photoshop layer via this widget. It will no longer selectable in the node when `layer_or_group` is linked.

#### output
* `text`: the text content of the TEXT layer.

#### potential error
* document not found
* layer not found
* the specific layer is not a text layer.