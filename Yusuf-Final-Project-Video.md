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