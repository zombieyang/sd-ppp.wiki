# ComfyUI | regional prompting in Photoshop by SD-PPP


## How to do this
First of all, Regional prompting is depend on these three new nodes by sd-ppp.
![image](https://github.com/user-attachments/assets/7f58efdc-5681-4c1b-9dd3-95fdad3025d4)
![image](https://github.com/user-attachments/assets/a437393b-2293-4b85-9f74-97ee31718367)
![image](https://github.com/user-attachments/assets/eebb1c16-6b03-4785-b089-e1d85bdb56bb)

so you can transfer the text in Photoshop text Layer, and transfer the mask from a linked layer represents the area.

1. Write 1 basic prompt and 3 regional prompts with the Photoshop text tool.

![QQ_1724501637603](https://github.com/user-attachments/assets/e11d28bb-6047-43fb-b7bc-e6d60f121ab1)

2. draw the mask regions 

![QQ_1724501600983](https://github.com/user-attachments/assets/5c2b448e-2218-4715-ae2e-8f464fb6939a)

3. link the mask layer to corresponding text layers.

![QQ_1724499987225](https://github.com/user-attachments/assets/0dfc0a23-5fbc-4d0c-afad-2e1244eebec6)

4. create nodes in ComfyUI.
    * Get text from Photoshop text layer.

      ![QQ_1724500264104](https://github.com/user-attachments/assets/218a264c-4856-4d95-bf34-bad1cb4867cb)

    * Get linked layer and its alpha as mask.

      ![QQ_1724500496196](https://github.com/user-attachments/assets/c19a8291-fdb9-478b-97df-7b783a7d59cc)

    * you can pack all of them to a group node to look simpler

      ![QQ_1724500420130](https://github.com/user-attachments/assets/1d1afa41-f71e-4aca-b24f-57c0b33a1596)
      ![QQ_1724500547986](https://github.com/user-attachments/assets/2582fe10-e18b-4039-aa05-d4f1c31a2def)


Now we have the masked areas and prompts. Then we have two choice: Comfy's builtin masked condition and Dense Diffusion. I won't deep in to explain them. Just see what it looks like in the end:
1. Comfy's builtin masked condition (with Flux):

![QQ_1724501233131](https://github.com/user-attachments/assets/2d34aa62-c5d4-41ef-ba28-4b83a83ef6ec)

2. Dense Diffusion (with SDXL):

![QQ_1724501778282](https://github.com/user-attachments/assets/f118b6ba-74dc-4674-9b8c-90f8cda9aaf5)
