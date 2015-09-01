There will be a PiTV_Library with some necessary Classes to integrate your Application.

To integrate your own Application into the PiTV, you only have to exntends your Main Class from the TVActivity Class of the PiTV_Library. The Activity will loaded about the default Constructor. This process is also in development and can be changed at any time.

**What about the Workflow**

Your Application will bound. Therefore the default Constructor will called, if the Application is loaded. So you should only initialize basic data in your default Constructor. Nor open Frames, neither open an other Application.
With the *Click* on the Application Icon, the Method call() is called. Here you can open your Frames and any kind of visual content. You can also listen to the IR Interface threw your Application, so you can implement an extended Remote Control or use the basic implementation for the IR Remote Control to navigate threw your App.
With the close Command, the Method close() is called. Here you should close all visual Content, but aware of deleting basic data. The Constructor will only recalled with the Restart of the PiTV Application.