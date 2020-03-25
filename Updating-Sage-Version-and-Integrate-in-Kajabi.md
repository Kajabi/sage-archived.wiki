Our delightful Sage repository is built to be integrated as a part of the `kajabi-products` repository as a gem, so keeping Sage's version up to date is important to ensure the latest safe gem can be installed in that other repository. 

Follow these steps to update Sage's version number:

1. On a new branch, modify `lib/sage/version.rb` to indicate the desired updated version number.
2. Update the Changelog here to accurately reflect what is included in this version.
3. Complete our normal PR process to review and merge this branch, including providing a link to the updated Changelog. _PR process should validate that this changelog reflects the included changes._

Once the updated version is merged into the `master` branch this new version can be included in `kajabi-products` and any other repositories that use the Sage gem.

Update this in `kajabi-products` as follows:

1. On a new branch, run `bundle update sage --conservative` to safely update just Sage and its necessary dependencies. Spin up the app to ensure the new gem does not create issues. Resolve any that occur.
2. Commit the changed files and open a PR. Follow the normal PR process, ensuring that at least the SRE team is included and approves before merging into master.
3. Once merged, the new gem can safely be used in consecutive work.