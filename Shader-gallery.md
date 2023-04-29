## Welcome to the shader gallery!

Here you will find examples of how each shader of the repo looks. For each shader I will be using a semitransparent window that only contains the following image over a black on white grid as an example:

<img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=50%></img>

*There will be some exceptions with some shaders that are better exemplified with other images*

The shaders are organized into three categories:
- **Artistic:** these are shaders that change how your windows look to fit some artistic style, purely for aesthetic purposes.
- **Practical:** shaders that fit a more practical role and might be useful in some way or another.
- **3DCamera:** in these shaders a 3D camera is emulated with the window being projected on the surface of a 3D object described in the shader.

Most (basically all) of these shaders have some properties that can be changed at the very start of the file. Everything is well commented so be sure read through them.

## Artistic 
These shaders don't like image compression at all, be sure to "right click > Open image in new tab" if you want to see how the shaders actually look.

### **dither**
Reduces the amount of colors and applies [dither](https://en.wikipedia.org/wiki/Dither#:~:text=Dithering%20is%20used%20in%20computer,from%20within%20the%20available%20palette.).

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227434828-d2137397-651c-4a9a-8574-adcbffa4a1d8.png" width=100%></img> |

### **old CRT** 
Tries to replicate the look of an old CRT TV. This one specially has quite a lot of configuration options at the start of it, make sure to check them out :).
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227437429-1a3a2754-dba5-41f7-a431-c225ec8323db.png" width=100%></img> |

### **chromatic aberration** 
Simulates [color aberration](https://en.wikipedia.org/wiki/Chromatic_aberration)
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/230251593-3a661586-b3d3-4008-8625-dd395ef5e006.png" width=100%></img> |

### **bloom**
Applies [bloom](https://en.wikipedia.org/wiki/Bloom_(shader_effect)). Works best for windows with bright pixels over dark ones, like a terminal.
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/235290093-7efe1f53-2c70-48ca-b9cd-b5b8788c972c.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/235290064-427040ef-1462-4cbd-b7bd-b9b9fcb85e94.png" width=100%></img> |

### **color based transparency**
Removes opacity from colors depending on how far they are from a "median color", creating a transparency gradient. Could be used for chroma keying.
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/235291555-096d3ffa-f8b5-48d8-9463-692af4321c45.png" width=200%></img> | <img src="https://user-images.githubusercontent.com/98569017/235291499-74989893-e5dc-4ddd-92e9-41c7e8bc7289.png" width=200%></img> |

### **value based transparency**
Like the shader above, but is based on a single value per pixel (like hue or brightness). Check the `window_shader` function to see what properties are available.
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/235291793-3db42871-b8f5-4880-97e0-1eff44d4b422.png" width=100%></img> |

### **window borders**
Applies window borders through a shader. Supports rounded borders and adds color shifting
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/235292497-1f769f16-b7bf-4e7d-8e35-2dfaa7b748e0.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/235292563-81dbd022-c4f6-4051-9d73-fd4074a2555a.gif" width=100%></img> |


## Practical

### **brightness change** 
Changes the brightness of every pixel proportionally.

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227438176-fb1b6ed9-edb6-4d23-a5c2-9e60a6215ccc.png" width=100%></img> |

### **gamma change** 
Works like the shader above, but for [gamma](https://pyimagesearch.com/2015/10/05/opencv-gamma-correction/#:~:text=There%20are%20two%20(easy)%20ways,range%20%5B0%2C%20255%5D.).

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227439476-f353323c-0ad4-45f4-9391-3406343dcd46.png" width=100%></img> |

## 3D Camera
You can change how the camera moves around the object in all of these shaders. There are some presets for camera movements you can use.

### **plane** 

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227445362-1acdd906-a42c-4155-8a4a-dcbff5da65c0.gif" width=100%></img> |

### **cross** 

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/227587546-6a99d253-96d0-4cf0-be4d-eff11bc80196.gif"></img> |

### **cube** 

| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/228735416-733ca6de-8135-4c2c-8f94-1127efb1d15b.gif"></img> |

### **cylinder**
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="https://user-images.githubusercontent.com/98569017/227434077-93c90fa5-a84f-4656-a16e-6a35b6e211f1.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/228736580-34062532-1739-4caa-8160-31310e1c6165.gif"></img> |

### **sphere**
| shader OFF | shader ON |
| :-:  | :-:  |
| <img src="]https://user-images.githubusercontent.com/98569017/235291486-b71857a8-826e-44ca-9564-ba940cdaec42.png" width=100%></img> | <img src="https://user-images.githubusercontent.com/98569017/228738381-5b26f98b-ccd7-4377-973f-4d1c4abc5232.gif"></img> |
