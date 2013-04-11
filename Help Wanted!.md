Premake is growing fast! I am trying to get myself out of the way as the current bottleneck to progress, and I could really use help dealing with these growing pains.

From my perspective (I'm open to other opinions) the biggest issue facing Premake right now is the lack of a formal, visible development process. There are plenty of people around to help, but most of them don't know how to contribute, or even realize that their contribution is needed.

With that in mind, here's my list of things that need to be done. Feedback is welcome—[jump into the forums](http://industriousone.com/forums/premake) to join the discussion.

## Develop a Development Process ##

Including but not limited to:

  * Contribution ideas for new users
  * How to write a great patch (pull request)
  * How to submit your patch (pull request)
  * How to get your patch approved (i.e. ask for feedback, keep it up to date, iterate)

Here are some great examples:

  * [Drupal's Contributor Guide](http://drupal.org/contribute)
  * [Ogre Developer's Guide](http://www.ogre3d.org/developers) (and [the old one](http://www.ogre3d.org/docs/OGREDeveloperGuide/index.html))

The goal here is to allow more people to get involved in the development process, particularly with reviewing and approving new contributions. This will allow me to use my time more effectively, as well as helping to identify important contributors who should be granted additional privileges or access (further speeding things up).

Patches and bug fixes are great, but until more people get involved they are going to continue languishing in the trackers.

## One Site to Rule Them All ##

One frequent complaint is that Premake development is too fragmented. [Stable](https://bitbucket.org/premake/premake-stable) and [development](https://bitbucket.org/premake/premake-dev) forks here on BitBucket, [issue tracking](http://sourceforge.net/p/premake/_list/tickets) on SourceForge, and [documentation](http://industriousone.com/premake/userguide) and [discussions](http://industriousone.com/forums/premake) on Industrious One.

My thoughts on this are:

  * Merge the Premake-dev and Premake-stable repositories

    Instead of two separate repositories, use stable and development branches within a single repository. This will make it easier for people to follow development, and easier to transplant changes between the two development paths.

  * Move issue tracking to BitBucket

    Move all of the issues from SourceForge to BitBucket. Since BitBucket's issue trackers are tied to specific repositories, it would be helpful to merge the Premake-dev and Premake-stable development first, so there can be one canonical issue tracker that covers both branches of development.

  * Move documentation to BitBucket

    Move everything from Industrious One to a BitBucket wiki (which again would be better done on a single repository, see above). I am aware of the drawbacks of using a wiki for documentation. I am also considering spinning off a Premake-specific sub-site on Industrious One where I can open up the permissions to more site editors and moderators, but I would really prefer to have everything on a community-owned site and, ideally, editable by people who don't necessarily have write access to the core source code.

  * Move discussion forums to ???

    I don't have any great ideas here. I know Atlassian is aware of this shortcoming of BitBucket, but I haven't heard of any specific plans to add discussions. I would prefer not to go back to a mailing list model, as I find them hard to follow, hard to search, and hard to reference in future discussions. But I'm open to ideas. If I spun off a separate Premake sub-site on Industrious I could port the existing forums over.

  * Keep downloads where they are

    Right now, SourceForge is probably the best place for these, so we can just leave them where they are.

## Enable Extensions ##

I would like to move toward a split development model: a small, well-defined core that provides project script parsing and object management, and a collection of extensions that turn that information into project files and other output.

It would be awesome if Premake could support every operating and development environment out there, and I know there are lots of users who would love to contribute in this area. But having all of that code in the core just isn't going to scale, not the way everyone would like. By splitting development in this way, a small group of people can focus on making the core system great (fast, flexible, extensible) while lots of people can build support for all the systems, languages, and toolsets out there, without waiting on some gatekeeper to approve their work.

  * Develop an official process for writing extensions

  * Develop an official process for sharing extensions

  * Formalize Premake's internal APIs and stop changing things so often.

  * Work with the existing contributors to get the current backlog of additions (Qt and D support come to mind) packaged up as extensions.

We recently set up the [Premake-cookbook](https://bitbucket.org/premake/premake-cookbook) repository to experiment with some of these ideas.
