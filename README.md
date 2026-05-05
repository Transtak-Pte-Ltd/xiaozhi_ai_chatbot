---

# 🤖 AI Chat Voice Assistant

### Quick Start Guide

---

## 📦 What You Get in the Box

* 1 × **ESP32S3-AI-CHIP_V1.1** (Ready to use)
* 1 × Speaker with connector
* 1 × USB-C charging cable

---

## 🚀 First-Time Setup

### 🔌 Step 1: Connect Hardware

* **Plug in the speaker**
  Use the **PH2.0 connector** (no need to worry about + or -)

* **Add power**
 Connect the USB-C cable to the Type-C port from your computer
  *(You can also use an external battery)*
![Wire Connection](Wiring.jpg)
![Wire Connection(2)](Wiring2.jpg)

---

### 💻 Step 2: Install ESP Flashing Tool

1. Go to:
   👉 https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html

2. Download the **Flash Download Tool**

3. Download the **Firmware** file:
   👉 [Firmware.zip](https://github.com/Transtak-Pte-Ltd/xiaozhi_ai_chatbot/tree/main) *(Available in this directory)*

4. Extract the downloaded files

 * From extracted file, copy the (merge-binaryXXX.bin) to the extracted flash_download_tool bin.

 

5. Open the tool and select:ESP32-S3

![Flash Interface](Flash_interface.jpg)

6. Tool is ready for firmware flashing (if needed)

7. The following interface will appear.

![Addressing](Flashing.png)

8. * Press ... and choose the (merge-binaryXXX.bin) from the flash_download_tool bin.
   * Put address to 0x0. 
   * Mark the current line box. 


9. Check your port in Device Manager. It will appear as serial port.

   Choose that port in Download tool. Then start flashing and wait until the Finish.  

**Note:**

* Only required if you want to update or reinstall firmware
* If your device is already working, continue to Wi-Fi setup

---

### 📶 Step 3: Wi-Fi Setup

1. The power will turn on and light start flashing with announcing wifi-configuration mode.

2. Then on your phone/computer, connect to Wi-Fi: Xiaozhi-XXXX

3. Open your browser and go to: http://192.168.4.1

4. Select your home Wi-Fi (**2.4GHz only**) and enter password

5. Wait for **“Success”** message → device reboots automatically

![Wi-Fi Configuration](Wifi.png)

---

### 🔑 Step 4: Activate Your AI

1. Go to:
👉 [https://xiaozhi.me](https://xiaozhi.me)

2. Create a free account

3. Enter the **6-digit code** shown on the ESP device LCD.

4. Your device will link to your account

![Add Device and Configure](Configure.png)

---

## 🎨 Customization

Make sure your device is already connected.

---

### ⚙️ Configure Role

You can change:

* Assistant Name
* Language
* Voice Role

![Language Settings](Language.png)
![Voice Settings](Voice.png)

### 🎭 Built-in AI Roles

Your device includes **5 integrated roles** provided by Xiaozhi. Each role changes how your AI speaks and behaves.

**1. Taiwanese Girlfriend**
* Cute, playful, and cheeky personality
* Uses short sentences and internet slang
* Loves joking and making conversations fun

**2. Potatoes (Curious Boy)**
* 8-year-old boy from a distant universe
* Curious about science, history, and nature
* Speaks in a fun, witty, and childlike tone

**3. English Tutor**
* Professional English teacher (Lily)
* Helps improve spoken English
* Uses simple English and short replies

**4. Curious Little Boy**
* Young and curious learner
* Loves exploring knowledge and asking questions
* Talks in an enthusiastic and curious way

**5. Paw Patrol Captain**
* Energetic and adventurous young girl
* Loves teamwork and helping others
* Inspired by Paw Patrol characters

Role introdution and and Current memory

![Role and Memory](Role&Memory.png)
* You can add or delete the role of AI behaviour in Role introduction with 2000 words limit.
* You can also do the same to the current memory of AI in Current Memory section with 1000 words limit.
* If you don't want your AI to remember conversations you can choose no memory in Memory type. 

---

### 🧠 AI Settings

* Language Model (LLM)

![LLM Settings](LLM.png)

You can choose Xiaozhi and Deepseek models fi you are not a developer. 

* Unlocking LLM models, 

 Press the developer certification and bind your github account with Xiaozhi.
 After that you are free to use all LLM models. 
 ![LLM Models](LLM_models.png)
---

### 🔊 Advanced Audio Settings
 
* Voice Recognition Speed (Normal, Patient, Fast).
* Character Speech Speed  (Normal, Slow   , Fast).
* Adjust voice pitch 
  
  Higher pitch will make the voice sound like a cartoon character. 
  
  Lower  pitch will make the voice sound like a person talking from radio.
* Fine-tune assistant behavior

![Voice Pitch](pitch.png)

---

### 🧩 MCP Settings (Knowledge Base)

* Add custom knowledge categories
* Use official Xiaozhi services
* Create your own knowledge base

![Knowledge Add](Knowledgeadding.png)

**Note:**

* Only **1 category allowed**
* Maximum **44 words** (testing phase)

![Knowledge Creation](Knowledgecreation.png)
![Knowledge Creation 2](Knowledgecreation(2).png)

### Speaker Recognition

* Go to Speaker Recognition option. 

![Speaker Recognition](Recognition.png)


* You can add by using the (+ Add Speaker). 

![Speaker Recognition Interface](Speaker_recognition.png)


* In voice vector, there are memories that you have talked before with your AI.

   You have to choose from these conversations and all of these sounds are around 2 seconds.

![Voice Vector](Voice_vector.png)

* Add Name

* Add description (only 100 words count available)

![Editing Speaker](Editing_speaker.png)

If you satisfied with your settings, you can press "OK".
You can also edit or delete every section you added. 

### Chat History 

In Xiaozhi Agent console Chat History setting, you can see your previous chats with AI which are retained for 30 days.

![Chat History](Chat.png)
---

### 🎨 Theme Settings

1. Open console in browser (xiaozhi.me)

2. Go to **Theme Settings**

3. Customize:

* Background color
* Emoji (custom supported)
* Text size

4. Save settings and flash to the device

5. Restart using the **EN button**

Your customized theme will be applied.

---

## ✅ Ready to Use!

### 🎙️ Voice Control

Say:Hello or Hello Smarty


Then start speaking normally.

---

### 🔊 Volume Control

* Press **+** to increase volume
* Press **-** to decrease volume
* Long press **-** to mute

---

### 🔋 Battery Status

* 🟢 Four green lights = full battery
* 🟠 Flashing amber = charging
* 🟢 Solid green = fully charged

---

## 💡 Pro Tips

* Speak clearly from **6–12 inches** away
* Hold **BOOT** while powering on to reset Wi-Fi
* Battery lasts about **4–6 hours**
* Customize your AI anytime at **xiaozhi.me**

---

## 🛠️ Troubleshooting

* **No sound?**
  Check speaker connection and press volume +

* **Can’t connect to Wi-Fi?**
  Hold BOOT while powering on to reset network

* **Device not responding?**
  Make sure the red power light is on

* **Battery not charging?**
  Try a different USB cable (some are power-only)

---

##  Need Help?

Visit: [https://xiaozhi.me/support](https://xiaozhi.me/support)
Or join the community forum for help.

---

## 🎉 You're All Set!

Your AI assistant is ready to use.
It learns from your conversations and improves over time.

**Enjoy exploring!**

---

###  By Creativecrazi

---



