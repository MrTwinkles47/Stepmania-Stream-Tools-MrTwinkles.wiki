**Make your own !random[whatever] commands**
* The random commands function by RegEx matching in pack name and chart credit fields.
* Put your URL-encoded expression in the command after `random=`.
* EXAMPLE: Let's say you wanted to make a command that picks a random official DDR/DS song:
    1. Your pack names all have `Dance Dance Revolution` or `Dancing Stage` in them.
    2. URL-encode your names: `Dance+Dance+Revolution`,`Dancing+Stage`.
    3. Add the regex 'OR' character (`|`, URL-encoded to `%7C`): `Dance+Dance+Revolution%7CDancing+Stage`
    4. Put this in the URL after `random=`: `random=Dance+Dance+Revolution%7CDancing+Stage`
    5. Final command (using SE variables):
```url
${urlfetch https://[URL]/rand_request.php?security_key=[KEY]&broadcaster=${channel}&user=${sender}&tier=${user.level}&game=${game}&random=Dance+Dance+Revolution%7CDancing+Stage&song=${queryescape ${1:|0}}}
```