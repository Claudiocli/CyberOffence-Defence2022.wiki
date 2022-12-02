Welcome to our project wiki!

# SPOILER

### Website

The CTF consist in a series of vulnerabilities interconnected with each other.

The first one that will be encountered is a `Type Juggling`, proper of php, in the <span class="hidden-text"> `login.php` page</span>. The back-end use a token to check if a user is an admin; this token, normally, would be set as a cookie (`account_type`) automatically by logging in thanks to the validation from the database in which are stored `username`, `password` and `account_type`.

<details> 
<summary>Spoiler first vulnerability</summary>
The validation use a loose comparison between the md5 hash of the `account_type` cookie and the md5 hash of the `account_type` string got from the db.
The type juggling can be exploited by using a "<a href="https://salmonsec.com/cheatsheet/type_juggeling#magic-hashes">magic hash</a>" because, as we can see from the table in the <a href="https://www.php.net/manual/en/types.comparisons.php#types.comparisions-loose">PHP documentation</a>, a `string` compared (with the loose comparison) to a `0` will return `true` in a version prior to PHP 8.0.0.

```PHP
echo 0 == "php";
// Output: 1
```

_N.B. The server runs on PHP 7.4.33._
</details>

The second vulnerability is a `Local File Inclusion` that is exploited by a `path traversal`.

<details>
<summary>Spoiler second vulnerability</summary>
The `path traversal` is located in the image of a *golden wall* visible only to an admin user:
<br/>
<img alt="Golden Wall" src="https://user-images.githubusercontent.com/43884655/205119753-1f287c98-96e0-4af7-ad85-ee05c0bf151a.png">

By altering the path retrieved by this image, the attacker will have to try to retrieve the `flag.txt` located in the root directory, being sure to use the more "linux-ish" `..\` symbols, instead of the more "classic" and Windows flavored `../`.

The path, indeed, will be filtered and it will modified in order to delete the `../` symbols inserted by the user.

_N.B. Depending if PHP is run on Windows, the eventual `\` will be internally converted into `/`; if not the vice versa (`/` into `\`) holds_
</details>