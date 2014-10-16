The end is in sight for a 5.0 release! 

I am looking for volunteers to help with these steps, and community manager(s) to keep it organized. If you can do any of these things, [get in touch](http://industriousone.com/contact), [post to the forums](http://industriousone.com/forums/premake), [send me a tweet](https://twitter.com/starkos), smoke signals, whatever. Work for a company that uses Premake? Consider donating a little time to help get us over this hump—you'll get a better tool, and I'll put your logo on the website and shower it with praise.

**[Discuss the roadmap in the forums](http://industriousone.com/forums/premake).**

## Split Off Premake 4.x ##

The [premake-stable](https://bitbucket.org/premake/premake-stable) repository is tracking development of the older 4.x codebase, and there are no plans to merge. The 4.x releases are still in wide use, so rework this repository to support on-going maintenance and documentation.

The biggest need is volunteers to help maintain the 4.x branch going forward. We can talk about where it goes from here—I had been thinking just bug fixes and support for the next version(s) of Visual Studio and Xcode—but maintainers would get a say about it. Ideally people working at a company with an existing investment in supporting 4.x projects (I know you're out there). Company logo on the website. Showers of praise.

* ~~Rename premake-stable as premake-4.x~~
* Spin up an issue tracker for 4.x bug reports
* ~~Migrate the [4.x documentation from Industrious One](http://industriousone.com/what-premake) to the [BitBucket wiki](https://bitbucket.org/premake/premake-stable/wiki/Home)~~ *(done, h/t [mba105](https://bitbucket.org/mba105); will retire old docs in upcoming website upgrade)*
* Find contributors to help maintain the 4.x branch
* Fix bugs on the 4.x branch

## Get Off Industrious One ##

This should be done before the release so there is a canonical place to point people for documentation and support. The documentation and discussions should be hosted somewhere the community can contribute.

* ~~Evaluate [Confluence](https://www.atlassian.com/software/confluence)~~
* ~~Evaluate [JIRA](https://www.atlassian.com/software/jira/) for better issue tracking~~
* Move discussions to ~~Confluence or~~ Google Groups (developers) and Stack Overflow (questions)
* Move documentation to ~~Confluence or~~ [BitBucket wiki](https://bitbucket.org/premake/premake-dev/wiki/Home)

**Update:** I spent a weekend with Confluence. It is excellent, but I don't think it would really add enough benefit to this project to justify the extra moving parts. Deciding to keep it all here on BitBucket, which is working well so far. Same with JIRA. That just leaves discussions to figure out.

## Automate Releases and Testing ##

Having a public-facing continuous integration environment will be important as we move toward modules and a more open development approach. I would also like to considering moving to a fixed release cycle, every [n] weeks for an n between 8 and 12 (I'm leaning toward 12). I can do it manually, but it would be better/easier if it were automated.

[Bamboo](https://www.atlassian.com/software/bamboo) from Atlasssian can do all of this, works with BitBucket (also from Atlasssian), and has an [open source project license](https://www.atlassian.com/software/views/open-source-license-request)

* [Request an open source project license](https://www.atlassian.com/software/views/open-source-license-request) for [Bamboo](https://www.atlassian.com/software/bamboo)
* Set up automated CI (see [this forum thread](http://industriousone.com/topic/public-facing-ci-system)).
* Set up automated builds

Everyone who said "we need more releases" please step forward.

## Improve Makefiles ##

A lot of new features have been added to Premake 5.0. The Visual Studio support for these features is quite good, but not everything has found its way into the Makefiles yet. Volunteers would be much appreciated to help find and fix those gaps.

(As a start, it would great to have a matrix on the wiki that lists the new 5.0 features from the What's New page, and shows which actions support which features.)

## Develop Modules ##

This is the biggest remaining task on the 5.0 roadmap: we need to exercise the module system, work out any issues, and finish the cleanup of the internal APIs. I have a module in the works but it may be some months yet before I'm allowed to share it. I've approached a few other people about working with me but no one has the time. I need volunteers who *do* have time to either take [the existing code](https://bitbucket.org/premakeext) that's [already out there](https://bitbucket.org/premake/premake-xcode), or spin up something of their own, and work with me on finding the gaps, finishing this stuff up, and getting it documented for other people to use.

In particular, we will need to get [the Xcode module](https://bitbucket.org/premake/premake-xcode) up and running before a 5.0 release.

**Update:** The Xcode module has been moved to into the Premake team space and I'm starting on the integration work. Still looking for volunteers to help move this and the other modules ahead.

## In Summary ##

* Rename premake-stable as premake-4.x and spin up an issue tracker
* Find volunteers to help maintain 4.x
* Move Premake discussions to ~~Confluence or~~ Google Groups
* Move Premake documentation to ~~Confluence or~~ BitBucket
* Set up Bamboo CI
* Automate fixed cycle releases
* Build modules
* [Donate time](/contact)

Thanks everyone, in advance, for your help! Please [comment, question, compliment and criticize over on the Premake forums](http://industriousone.com/forums/premake)!