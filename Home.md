<div style="font-size:250%; border:none; margin:0; padding:.1em; color:#000;"><b>Descartes' Daemon</b></div><br>
<div style="font-size:162%; border:none; margin:0; padding:.1em; color:#000;"><i>"The Ultimate Hardware Abstraction Layer"</i></div><br>

# What is Descartes' Daemon?

Descartes' Daemon is an emulated imaging solution for organizations who have a need to have many systems setup with identical software, but run on top of many different types of hardware.   It accomplishes this goal by having a modified lightweight form of Ubuntu which runs Descartes' Daemon which in turn runs the main (guest) operating system, thus in essence Descartes' Daemon acts as middleware between the hardware and the guest operating system, or as our motto says ''"the ultimate hardware abstraction layer"''.

# How do I get and install Descartes' Daemon?
We have just released our first beta (0.1.0 beta) of Descartes' Daemon.  While this beta has a lot of kludges and a few major bugs still, it basically works.  You can download it at [http://vubuntubox.org/releases/VubuntuBox-0.1.0.iso http://vubuntubox.org/releases/VubuntuBox-0.1.0.iso].  You just need to write this iso to a CD, and boot from it, and you can use Descartes' Daemon.  (WARNING: Descartes' Daemon erases the hard disk of the machine it is loaded on!!!!)   You can also get the source files and make your own ISO by going to the [https://github.com/JacobJWalker/VubuntuBox Descartes' Daemon GitHub Repository].  You can also look at our [[changelog]] to see previous releases and currently known bugs and kludges in the current release.

# How do I get Involved?
While Descartes' Daemon is building on top of mature open source project (Lubuntu, Openbox & VirtualBox), it is still in its infancy, not yet being out of the alpha stage of development.   So this is a perfect opportunity to get involved at the "ground floor" of this project.  See the page about [[Getting Involved]] for more details.

# Why is Descartes' Daemon being developed?

Descartes' Daemon is being developed with the support of [http://www.hccts.org Highlands Community Charter and Technical Schools] (HCCTS).  Similar to many schools and organizations in general, they have a need to have identical operating systems and software on many different computers.  But as a start-up charter school, they need to rely on being able to obtain hardware via donations and low cost purchases, which has meant that there are many types of hardware that needs to have the same software run on.  This means that the traditional method of hard drive imaging, does not work well because especially with Windows, copying an image from one platform to another often does not work, and multiple images would generally be required (although there are some who have been successful with creating more generic images).

HCCTS hopes that Descartes' Daemon will lower their support costs by being able to be installed nearly unattended, and by using the snapshot feature of Descartes' Daemon, if a system runs into problem, it can have a complete rollback to a previous point in time.  Further, by being completely free libre open source software (FLOSS), it can have a lower price tag.  (Although development costs may counteract part of this savings to them)

# Where did Descartes' Daemon get its name?

Descartes' is the first known philosopher to think about the possibility that everything in the world is an illusion.  He said that an "[evil demon](https://en.wikipedia.org/wiki/Evil_demon)" could be creating this complete illusion.  This is basically the same concept that was used in [The Matrix](https://en.wikipedia.org/wiki/The_Matrix) movies.  Because the Descartes' Daemon distro's goal is to have a transparent environment for the end user to basically not know they are running on a virtual machine and for the Guest OS to run on nearly any standard hardware, this concept is apropos. Further, the UNIX concept of "daemons" is quite similar (although originally based on [Maxwell's Demon](https://en.wikipedia.org/wiki/Maxwell%27s_demon), not Descartes'), so the concept fits here also.

The project was originally called “VubuntuBox” which was derived by squishing together the names “VirtualBox”, and “Ubuntu”. But, we soon realized we didn't want to be tied forever to one specific set of technologies.  So we decided to change the name sooner than later.

# What are the Advantages of Descartes' Daemon?

## Potential Reduction in Development Costs

First, Descartes' Daemon generally reduces the cost of development of the system to be cloned.  It does this first because that system can be developed on any computer, and it only needs to be created once.  While with traditional hard drive imaging technologies, multiple image files would need to be made, with one for each type of computer it was going to be used on.

## Potential Reduction in Support Costs

Descartes' Daemon can help organizations to reduce support costs, by having computer installations being more automated, and by using the Snapshot feature of Descartes' Daemon, systems can be quickly reset back to a previous state, which can quickly fix viruses, etc.  Descartes' Daemon also makes transferring users to new hardware a breeze, as the virtual machine can be copied as a single file to a new machine, so the user never loses any of their work, or sees any difference from before.
 
# What are the Disadvantages of Descartes' Daemon?

Descartes' Daemon has many advantages, but before using it, you should be aware of the disadvantages.  

## Lack of Support

First, it is Beta software, which doesn’t have much of a community yet, so getting help might not always be the easiest.  (Although it is based off of Ubuntu, with relatively minor changes overall.  And Ubuntu has a very large community of users)
There are less drivers supported with Ubuntu

## Performance Issues

Descartes' Daemon will generally cause your machines to run slower, because there is an additional operating system that is always running.

## Added Complexity

Descartes' Daemon adds a middleware layer in between the operating system(s) you are trying to run, and the hardware.   Further, this middleware is Linux-based, and there are far more computer nerds who still know about Microsoft Windows than those who know about GNU/Linux environments.

# Who is Developing Descartes' Daemon?
The [[Descartes' Daemon Development Team]] is being supported by [http://www.hccts.org Highlands Community Charter and Technical Schools].

# Other Related Web Pages
* [Jacob Walker's Blog Postings about Descartes' Daemon](http://jacobjwalker.effectiveeducation.org/blog/category/information-and-communication-technology/DescartesDaemon/)
* [Descartes' Daemon Zotero Group](https://www.zotero.org/groups/descartes_daemon)
* [Descartes' Daemon GitHub Repository](https://github.com/JacobJWalker/DescartesDaemon)

== Pages on this Wiki ==
* [[Getting Involved]]
* [[changelog]]
* [[Descartes' Daemon Development Team]]
