
**Win32 API** - This API is the gateway to everything in windows, knows how to handle lots of resources from files to graphics , devices etc.

**Kernel32 DLL** - A core system library provides access to the fundamental features of windows , The name kernel32 dll can be misleading the kernel part in the name suggest its directly related to the operating system but actually its a usermode DLL
It has its name because , kernel32 dll provides essential system function in usermode but it has its name becuase its wraps many core os functions that calls into kernel mode for you .

### Key Components of the Win32 API (The "What")

The API is a giant toolbox. Here are some of the main drawers in that toolbox:

1. **Base Services:** The core fundamentals.
    
    - **File System:** Functions to create, read, write, and delete files (`CreateFile`, `ReadFile`, `WriteFile`).
        
    - **Memory Management:** Functions to ask Windows for memory to use (`VirtualAlloc`, `HeapAlloc`).
        
    - **Processes & Threads:** Functions to run other programs (`CreateProcess`) or do multiple things at once inside your own program (`CreateThread`).
        
    - **Registry Access:** Functions to read and write settings to the Windows Registry (`RegGetValue`, `RegSetValue`).
        
2. **User Interface (UI) Services (Windows GUI):** This is how you create what the user sees.
    
    - **Windows, Buttons, Menus:** Functions to create the visual elements: `CreateWindowEx()`, `CreateMenu()`, `CreateButton`.
        
    - **Message Loop:** The heart of every Windows GUI program. Windows sends "messages" to your program for everything: "The mouse was clicked!" (`WM_LBUTTONDOWN`), "The window needs to be painted!" (`WM_PAINT`), "The user pressed a key!" (`WM_KEYDOWN`). Your program's job is to listen for these messages and respond to them.
        
3. **Graphics Device Interface (GDI):** The original way to draw shapes, text, and images on the screen. Think of it as the painting part of the API for things like drawing the inside of a window.
    
    - **Functions:** `TextOut()` (draw text), `Rectangle()` (draw a rectangle), `BitBlt()` (draw an image).
        
4. **Other Services:** There are many more for networking, sound, security, etc.


