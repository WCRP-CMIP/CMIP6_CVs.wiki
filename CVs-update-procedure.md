# Procedure for updating CVs

1. Ensure that you are working with the most recent version of the CVs
    * `git pull`

2. Create branch
    * `git branch issue<number>_<username>_<issue description>`
    * `git switch issue<number>_<username>_<issue description>`

3. Make changes via `src/writeJson.py` script and review differences to master (`git diff master`)
4. Push changes to github and create pull request
    * `git push origin issue<number>_<username>_<issue description>`
    * create pull request via github interface
5. Review changes, merge into master and delete branch via github
6. Delete local branch
    * `git branch -D issue<number>_<username>_<issue description>`
7. Tag release and push to github
    * `git tag -a <release number> -m "<release comment>"`
    * `git push origin <release number>`


