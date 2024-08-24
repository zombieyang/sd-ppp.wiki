> latest updated in 1.3.0. If any info is out of date please submit a [issue](https://github.com/zombieyang/sd-ppp/issues)

## All SD-PPP related node
All the node by SD-PPP has two state in Photoshop connected and disconnected

####  Disconnected state
<img src="https://github.com/user-attachments/assets/5acf967c-c580-4f8e-87a5-14950cafaa97" width=400 />

* You can download the Photoshop `.ccx` plugin in this state

#### Connected state
<img src="https://github.com/user-attachments/assets/ce60a9f8-4af5-4ecd-aa98-b151d4b2d858" width=400 />

* The Page ID will show here. The ID is used to identify the line in the Photoshop plugin panel

<img src="https://github.com/user-attachments/assets/33de4782-a37b-464c-b87f-cebca89a4d4a" width=400 />

------

## Get Image From Photoshop
<img src="https://github.com/user-attachments/assets/e968c443-968f-40c8-91bc-d85692946505" width=400 />

#### input 
* `document`: select the Photoshop document (Untitled-1.psd etc.) for getting via this widget or a link by DOCUMENT output.
* `layer_or_group`: select the Photoshop layer via this widget or a link by LAYER output.
* `bound`: select the image boundary for getting via this widget or a link by BOUNDARY output.

#### output
* `rgb_out`: the image got from PS without alpha. Link it to vae encode.
* `alpha_out`: the alpha channel of the image. It can be useful for `Join Image with Alpha`, or for inpaint/outpaint with `InvertMask` 

#### potential error
* document not found
* layer not found

## Send images to Photoshop
<img src="https://github.com/user-attachments/assets/b4dcadb7-9408-45cf-bc03-98f959b6b5a6" width=400 />

#### input 
* `image`: The input image. It could be a batch of image.
* `document`: select the Photoshop document (Untitled-1.psd etc.) for sending via this widget or a link by DOCUMENT output.
* `layer_or_group`: select the Photoshop layer via the widget or a link by LAYER output.
* `bound`: select the image boundary for sending via the widget or a link by BOUNDARY output

#### potential error
* layer not found

## Get Text From Photoshop
<img src="https://github.com/user-attachments/assets/3b617c6c-de0f-4a99-8e78-51d10f240f90" width=400 />

#### input 
* `document`: select the Photoshop document (Untitled-1.psd etc.) for getting via the widget or a link by DOCUMENT output.
* `layer_or_group`: select the Photoshop layer via the widget or a link by LAYER output.

#### output
* `text`: the text content of the TEXT layer.

#### potential error
* document not found
* layer not found
* the specific layer is not a text layer.

### Get Document
<img src="https://github.com/user-attachments/assets/5991ad9d-53df-4304-9542-6b4e0b966493" width=400 />

#### input
* `document_name`: select the Photoshop document (Untitled-1.psd etc.) for getting via this widget.
#### output
* `document`: the DOCUMENT data that you can link to other SD-PPP node
* `canvas_bound`: ths BOUNDARY data that you can link to other SD-PPP node

### Get Layer By ID
<img src="https://github.com/user-attachments/assets/751a4282-a882-465d-a1ce-da7d687fe538" width=400 />

#### input
* `document`: the DOCUMENT data that link by other SD-PPP node
#### output
* `layer_or_group`: the LAYER data that you can link to other SD-PPP node
* `layer_bound`: the BOUNDARY data that you can link to other SD-PPP node
* `layer_info`: the LAYER_INFO data that you can link to ParseLayerInfo

### Get Layers In Group
<img src="https://github.com/user-attachments/assets/fdd1dcd3-f39d-4eef-8924-0ea8f66e5d02" width=400 />

> current version(1.3.0) only the first matched layer would be returned.
#### input
* `layer_or_group`: the LAYER data that link by other SD-PPP node
#### output
* `layer_or_group`: the LAYER data that you can link to other SD-PPP node
* `layer_bound`: the BOUNDARY data that you can link to other SD-PPP node
* `layer_info`: the LAYER_INFO data that you can link to ParseLayerInfo

### Get Linked Layers
<img src="https://github.com/user-attachments/assets/9a1b7077-39e8-4a79-b287-51a125709dc7" width=400 />

> current version(1.3.0) only the first matched layer would be returned.
#### input
* `layer_or_group`: the LAYER data that link by other SD-PPP node
#### output
* `layer_or_group`: the LAYER data that you can link to other SD-PPP node
* `layer_bound`: the BOUNDARY data that you can link to other SD-PPP node
* `layer_info`: the LAYER_INFO data that you can link to ParseLayerInfo

### Parse Layer Info
<img src="https://github.com/user-attachments/assets/f2a431b2-2e71-4aad-9e22-387938f4c6d3" width=400 />

#### input
* `layer_info`: the LAYER_INFO data that link by other SD-PPP node
#### output
* `bound_left`: primitive.
* `bound_top`: primitive.
* `bound_right`: tprimitive.
* `bound_bottom`: primitive.
* `opacity`: primitive.