## When Vercel Deploy/Next build logs "Module not resolve"
It turns out that when changing the casing on a file, GitHub decides to ignore this, however it is important to us since there is a lot of casing conventions on NextJS.
### Solution:
Edit the git configuration by running this command:
```bash
git config core.ignorecase false
```