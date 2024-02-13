# Overview
- This video showcases the development and functionality of a custom shell. The shell, deployed within a QEMU simulation, supports standard commands, built-in commands, piping, signal handling, and managing foreground and background processes. The project emphasizes practical applications of embedded Linux concepts, focusing on customization and system-level programming.

# Video Outline

https://drive.google.com/file/d/1SPjwxqtQHR8m7m48u2CtvLylWpxOgEng/view?usp=sharing

Demonstration of Shell Features
- Commands: pwd, and ps.
- Built-in Commands: cd, exit, and help.
- Piping: Use ls and grep together to filter directory contents.
- Foreground and Background Process Management: Demonstrate running and managing tasks in the foreground and background.
- Signal Handling: Show how the shell responds to different signals.

# Challenges

- Making the Shell the Default in Yocto: Editing the Yocto recipes and configuration files to specify the custom shell as the default. This involved understanding the Yocto build process, particularly the parts that configure the system's shell.

- Implementing Signal Handling: Ensuring the custom shell can appropriately manage signals, which are crucial for controlling processes and handling interruptions.

# Lessons Learned

**So, what did I learn from all of this :**

- Master the Basics: Solid fundamentals are essential, especially when tackling big challenges like integrating into Yocto and system programming.

- Embrace Problem-Solving: Persistence and creativity are crucial when facing obstacles. Keep trying until you find a solution.

- Patience Pays Off: Success often comes from enduring through difficulties. Stay patient and keep pushing forward.

- Learn from Mistakes: Every misstep is an opportunity to learn and improve. Don’t be afraid to make mistakes; they’re part of the journey.

- Seek Support: Don’t hesitate to ask for help and share your challenges with others. A fresh perspective can lead to breakthroughs.