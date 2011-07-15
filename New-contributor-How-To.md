# Getting the source

1. Fork https://github.com/ceylon/ceylon-compiler
1. Clone ceylon-spec on your machine
`$ git clone git@github.com:ceylon/ceylon-spec.git`
1. Install the typechecker
`$ cd ceylon-spec; ant publish`
1. Clone ceylon-compiler on your machine
`$ git clone git@github.com:YOUR_GITHUB_USERNAME/ceylon-compiler.git`
1. Add the upstream remote:
`$ cd ceylon-spec; git remote add upstream git@github.com:ceylon/ceylon-compiler.git`
1. Run the tests to check that everything is working (a few tests may fail)
`ant test`
1. Import both projects into Eclipse (see README.Eclipse in ceylon-compiler)
1. In Eclipse, run the unit tests: `com.redhat.ceylon.compiler.test.AllTests`

# Typical workflow

1. Check out the [TODO](TODO) for things to do.
1. Ask on our ceylon-dev mailing list for what to do.
1. Create a new branch for the new feature `$ git checkout -b my-next-feature-name`
1. Fix everything
1. Make small commits, one for each functionality (ex: added this function, added new feature, added tests for new feature): `$ git add …; git commit`
1.1. Possibly if you need to, use `git add -p …` to commit only parts of a file.
1. Once you're done with your patches, go back to the master branch to update it with the latest upstream changes: `$ git checkout master; git pull upstream master`
1. Send your updated master branch to your github fork: `$ git push`
1. Rebase your work on the latest master: `$ git checkout my-next-feature-name; git rebase master`
1. Push your branch to github: `$ git push origin my-next-feature-name`
1. Make a pull request for your branch
1. Go to https://github.com/YOUR_GITHUB_USERNAME/ceylon-compiler
1. Select your `my-next-feature-name` branch
1. Click on `Pull request`
1. Describe your work and click on `Send pull request`
1. Now the compiler team will be notified and incorporate the patches in upstream.
1. Now you can go back to your master branch and ask for new things to do: `$ git checkout master`
1. Don't forget to keep your master branch up-to-date and push it to your fork: `$ git pull origin master; git push`
1. WHEN your work has been accepted upstream (and not before) you can delete you feature branch: `$ git branch -d my-next-feature-name`

# Ceylon compiler components

The ceylon compiler is an extension of the Javac compiler, which handles both .java and .ceylon files. Contrary to Javac, all the type checking in the Ceylon compiler is done in the typechecker component (the ceylon-spec project)