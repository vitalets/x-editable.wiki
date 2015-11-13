X-editable release steps:

0. Check that all needed features are merged to dev branch
git branch -v  # should display only dev and master

1. Run grunt testall (will use phantomjs)
   Additionally run tests manually in Firefox, IE, Chrome!

2. make release branch
git checkout -b release-1.0.5

3. Update version in package.json
   Update version in Package.nuspec (also write briefly release notes)
   Update version in bower.json
   Update version and release date CHANGELOG
   DONT update version in Readme.md (CDN link), as they dont update instantly
   DONT update version in CDN link on gh-pages branch as they dont update instantly

git commit -am'set version 1.0.5 + changelog'

4 Build artefacts
  > grunt build
  Check that there is stuff in dist directory

4.1.1 Update documantation:
   - in gh-pages run: build data-docs-dist-zip
   - check manually how looks gh-pages html in browser (it's beta of http://vitalets.github.io/x-editable)
   - check distributive download links on gh-pages html
   - check manually that demo works in all modes! (important! You may forget to put new liraries in gh-pages)

4.1.2 If something should be corrected in docs — do it. Commit to release branch and run again
> grunt build; build data-docs-dist-zip

4.1.2+ If everything ok with docs, commit it: git ci -am'build'

4.1.3 Write release note directly in html, put today date
commit в gh-pages-dev!
merge gh-pages-dev в gh-pages

5. Return to x-editable. Merge release branch to master (--no-ff)
git checkout master
git merge --no-ff release-x.x.x

6. make tag
git tag x.x.x

8. also merge master to dev, to keep all changes
git checkout dev
git merge master

8.1 remove release branch
git branch -d release-x.x.x

9. Push everything to github (dev + master)
git push origin
git push --tags origin (tags)

11. Push gh-pages to github (branches gh-pages & gh-pages-dev)
gh-pages: git push origin

12. Check on production gh-pages и zip. Check demo.

13. Copy paste release-notes to github wiki

14 Deploy nuget. Run in x-editable/lib:
   nuget pack
   nuget push x-editable.x.x.x.nupkg
   rm x-editable.x.x.x.nupkg

15.1 Update cdnjs:
  - git pull upstream
  - copy dist to <path to forked cdnjs>\cdnjs\ajax\libs\x-editable\<version>
  - update version in package.json
  - git add .
  - git ci -m'update x-editable to 1.5.0'
  - git push origin
  - pull request
  

15. Tweet about new version (xeditable, re-tweet vitpotapov)
16. Open whiskey and relax :)