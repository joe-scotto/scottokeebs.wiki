
1. Can I use any of these files for commercial use?
    - **No, absolutely not.** I release these for free so people can build them, not make a profit off them. Refer to the repository [license](https://github.com/joe-scotto/scottokeebs/tree/main/LICENSE.md) or the one included within each keyboard folder for specifics.
    
2. Can I buy one from you?
    - **Yes.** The project will remain free but to support it, I do offer cases, builds, kits, and more over at [scottokeebs.com](http://scottokeebs.com)
    
3.   Why do you use so many standoffs and screws in your builds?
    -   Since my boards use 3D printed plates, this gives them much better stability. It also helps improve stabilizer performance for keys that require them.
    
4.   How exactly do I build a handwired keyboard?
     -   I made a [video](https://www.youtube.com/watch?v=hjml-K-pV4E) explaining everything you need to know.
    
5.   Why is `qmk compile` not working?
     -   This most likely means the board hasn't been merged into the [qmk_firmware](https://github.com/qmk/qmk_firmware) repo yet. If this is the case, you can simply copy the `QMK` folder into `qmk_firmware/keyboards/handwired/jscotto` and rename it to the respective keyboard.
    
6. Can I have just the `.hex` firmware file?
    - Yes, in each keyboards `Firmware` directory I provide my personal map for that board, typically in Colemak. There also might be variants of that keymap. You can normally flash this with [QMK Toolbox](https://github.com/qmk/qmk_toolbox) if you don't want to compile the firmware yourself or run into issues.