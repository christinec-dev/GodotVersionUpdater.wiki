I understand the struggle of not having the Steam version of Godot that auto-updates. If you’re like me, you might have been manually updating Godot via the website. This involves downloading the new stable version, extracting it, and then opening it. This _tedious_ process has caused me to stick with older versions of Godot for much longer than I’d like to admit. As a result, I’m always late to enjoy the latest updates and features — which in the fast-paced world of game dev, is stressful.

For example, I didn’t download Godot version 4.2 until **three months** after its release because I was too lazy to visit the website and update it. This isn’t the first time I’ve done this. Even now, I haven’t updated my engine to Godot 4.3, which was released a week ago.

![Godot Version Update](https://cdn-images-1.medium.com/max/400/0*dA5M4ZD_09qqpr5Y.gif)

So, how can I fix this issue? Well, as a developer, I believe in working smarter — not harder. Instead of just manually updating by navigating to the website and clicking a button, I decided to invest hours of blood, sweat, and tears to create a plugin to automate this process. Easy, peasy.

And so my plugin was created. I’d like to share it with you, so you can update Godot within my editor and stay current with the latest version features. Okay, so let’s finally get rid of my ancient version of Godot and upgrade to Godot version 4.3.

Let’s start by opening up a blank project, and importing and activating my Plugin.

![Godot Version Update](https://cdn-images-1.medium.com/max/218/1*m5az577kcPtujaxdKjgVXA.png)

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*EWDQ9eGkjzEBa9VXnslXFw.png)

If activated and installed correctly, there should be a new workspace available at the top called “Godot Version Updater”.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*9z_f1CRqeon0usgi4nznXA.png)

Now, this workspace is made out of four parts:

- A **directory** selector (where you want to save your engine);

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*D4kyqgXzMH40ouaMWeTF-w.png)

- A **console** (to show you what’s happening);

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*ksPbCC1k-R68ny9QhWa2Yg.png)

- A panel showing **version information** (current, latest, and an option to enable .NET support);

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*Kdcb3J_UT0its_9jnhWmLQ.png)

- A **button** to install the latest update.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*AqNGfEbjv_9azu2HKyhWNQ.png)

By default, the plugin will download the latest version to your /Downloads folder. If you want to change this directory, click on the “NEW DIRECTORY” button.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*0gkzo_RaQKUV-aKBfSXQPA.png)

If you are using Godot and GDScript, leave the “.NET Support Enabled” checkbox unchecked. If you are using Godot and C#, check this button so that it can install the .NET binaries.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*DW2fOhi0B9XoRnPUv7Y3cQ.png)

When you’re ready, click the download button. You will see the console update you on the progress it's made. It might hang a bit on the “Starting download…” output because this is where it is downloading the update — so just be patient.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*F8E145UGI3s-BmisH5eK-g.png)

Once it’s done, it will open the directory where it has installed the update and it will highlight the executable file.

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*9W3Wgkl-FNKZ7I6NpYAwfw.png)

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*I2oA7M9IqdjX1Ys1_IstVw.png)

If you are on `Linux/MacOS/Android`, you will still have to manually extract the folder and open the executable. If you are on `Windows`, the plugin will automatically open up your project in the latest version of Godot.

It might seem that your old version is crashing, but this is just because the project is open in two different versions. Just exit the old version, and it should be fine.

If everything works, it should open up the latest version, and the “Current Version” value should be the same as the “Latest Version” value!

![Godot Version Update](https://cdn-images-1.medium.com/max/1024/1*UnH-C7xChkQeSkAj0g_5Xg.png)

![Godot Version Update](https://cdn-images-1.medium.com/max/1015/1*q6-yTBZ9-eU8XVCj9cLlHA.png)

As you can see, my Godot has been updated from version 4.2.2 to version 4.3 without me having to manually do it on the website. Now whenever I need to update my project, I will just run my blank project with my plugin installed, and click the button. It will automatically fetch the latest version!

![Godot Version Update](https://cdn-images-1.medium.com/max/480/0*UOTS2UfXAbNpIRhj.gif)

---

### Conclusion

If you want to use my plugin to upgrade your Godot engine or just try it out, you can download it now:

- [GitHub](https://github.com/christinec-dev/GodotVersionUpdater/tree/main/addons/godotversionupdater)
- AssetLib (Awaiting Approval)

If you find bugs in this plugin, please let me know and I will get to fixing the plugin!