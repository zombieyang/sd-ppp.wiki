This wiki is old, you can refer to the latest workflow: [>openart.ai](https://openart.ai/workflows/tiger_vicious_50/photoshop-regional-prompt/R2RIyZxRw91KFEpN9MnI)

But you can still read as a reference

------
This wiki is old, you can refer to the latest workflow: [>openart.ai](https://openart.ai/workflows/tiger_vicious_50/photoshop-regional-prompt/R2RIyZxRw91KFEpN9MnI)

But you can still read as a reference

------
This wiki is old, you can refer to the latest workflow: [>openart.ai](https://openart.ai/workflows/tiger_vicious_50/photoshop-regional-prompt/R2RIyZxRw91KFEpN9MnI)

But you can still read as a reference

------

<img width="988" alt="image" src="https://github.com/user-attachments/assets/572aaef7-fe1e-4be6-9311-811deae9790a">
<img width="988" alt="image" src="https://github.com/user-attachments/assets/2dac7f73-7e31-4450-9357-46500098c374">
<img width="988" alt="image" src="https://github.com/user-attachments/assets/49bb088f-fdea-4700-8a13-439b101f86b6">

[[download workflow and .psd]](https://discord.com/channels/983223079226470410/1277933174046855282/1277933174046855282)

# How to do this

### description
First of all, Regional prompting is depend on these three new nodes by sd-ppp.

<img src="https://github.com/user-attachments/assets/7f58efdc-5681-4c1b-9dd3-95fdad3025d4" width=400 />
<img src="https://github.com/user-attachments/assets/a437393b-2293-4b85-9f74-97ee31718367" width=400 />
<img src="https://github.com/user-attachments/assets/eebb1c16-6b03-4785-b089-e1d85bdb56bb" width=400 />

so you can transfer the text layer as prompt, and transfer the linked layer of the text to represents the area.

### step1. Write prompt and draw the area

1. Write 1 basic prompt and 3 regional prompts with the Photoshop text tool.

<img src="https://github.com/user-attachments/assets/e11d28bb-6047-43fb-b7bc-e6d60f121ab1" width=800 />

2. draw the mask regions 

<img src="https://github.com/user-attachments/assets/5c2b448e-2218-4715-ae2e-8f464fb6939a" width=800 />


### step2. Build the workflow

1. link the mask layer with prompting text layers.

<img src="https://github.com/user-attachments/assets/0dfc0a23-5fbc-4d0c-afad-2e1244eebec6" width=300 />

2. create nodes in ComfyUI.
    * Get text from Photoshop text layer.

      <img src="https://github.com/user-attachments/assets/218a264c-4856-4d95-bf34-bad1cb4867cb" width=800 />

    * Get linked layer and its alpha as mask.

      <img src="https://github.com/user-attachments/assets/c19a8291-fdb9-478b-97df-7b783a7d59cc" width=800 />

    * you can pack all of them to a group node to look simpler

      <img src="https://github.com/user-attachments/assets/1d1afa41-f71e-4aca-b24f-57c0b33a1596" width=200 />
      <img src="https://github.com/user-attachments/assets/2582fe10-e18b-4039-aa05-d4f1c31a2def" width=400 />


Now we have the masked areas and prompts. Then we have two choice: Comfy's builtin masked condition and Dense Diffusion. I won't deep in to explain them. Just see what it looks like in the end:
1. Comfy's builtin masked condition (with Flux):

<img src="https://github.com/user-attachments/assets/2d34aa62-c5d4-41ef-ba28-4b83a83ef6ec" width=1024 />

2. Dense Diffusion (with SDXL):

<img src="https://github.com/user-attachments/assets/f118b6ba-74dc-4674-9b8c-90f8cda9aaf5" width=1024 />

### step3. Get result in Photoshop

Use this node to send result image back to Photoshop

![QQ_1724679814552](https://github.com/user-attachments/assets/919b4c1c-9be9-409c-8bce-5a48763e7713)

Keep prompting in Photoshop until you get the result.

![85dbb2cf7bc1397af2c3f822e6a3ce7c](https://github.com/user-attachments/assets/6c2cb2cd-01cd-4791-b582-3304a5b75c43)
