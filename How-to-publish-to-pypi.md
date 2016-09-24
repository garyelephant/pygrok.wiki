*    convert README.md to README.rst

```
pandoc --from=markdown --to=rst --output=README.rst README.md
```

*    prepare for `.pypirc` configuration file in $HOME dir


*    publish to pypi

```
python setup.py register -r pypi
python setup.py sdist upload -r pypi
```

---

http://peterdowns.com/posts/first-time-with-pypi.html