# Methods

The following methods are implemented:

```
new Gettext(args)
textdomain  (domain)
gettext     (msgid)
dgettext    (domainname, msgid)
dcgettext   (domainname, msgid, LC_MESSAGES)
ngettext    (msgid, msgid_plural, count)
dngettext   (domainname, msgid, msgid_plural, count)
dcngettext  (domainname, msgid, msgid_plural, count, LC_MESSAGES)
pgettext    (msgctxt, msgid)
dpgettext   (domainname, msgctxt, msgid)
dcpgettext  (domainname, msgctxt, msgid, LC_MESSAGES)
npgettext   (msgctxt, msgid, msgid_plural, count)
dnpgettext  (domainname, msgctxt, msgid, msgid_plural, count)
dcnpgettext (domainname, msgctxt, msgid, msgid_plural, count, LC_MESSAGES)
strargs     (string, args_array)
```

## new (args)

Several methods of loading locale data are included. You may specify a plugin or alternative method of loading data by passing the data in as the "locale_data" option. For example:

```javascript
var get_locale_data = function () {
plugin does whatever to populate locale_data
return locale_data;
};
var gt = new Gettext('domain' : 'messages',
                  'locale_data' : get_locale_data() );
```

The above can also be used if locale data is specified in a statically included script tag. Just specify the variable name in the call to new. 

Ex:

```javascript
var gt = new Gettext('domain' : 'messages',
                      'locale_data' : json_locale_data_variable );
```

Finally, you may load the locale data by referencing it in a <LINK> tag. Simply exclude the 'locale_data' option, and all <LINK rel="gettext" ...> items will be tried. The link should be specified as:

```html
<link rel="gettext" type="application/json" href="/path/to/file.json">
<link rel="gettext" type="text/javascript"  href="/path/to/file.json">
<link rel="gettext" type="application/x-po" href="/path/to/file.po">
<link rel="gettext" type="application/x-mo" href="/path/to/file.mo">
```

Args:

  - domain
    The Gettext domain, not www.whatev.com. It's usually your applications basename. If the .po file was "myapp.po", this would be "myapp".

  - locale_data
    Raw locale data (in json structure). If specified, from_link data will be ignored.

## textdomain (domain)

Set domain for future gettext() calls

A message domain is a set of translatable msgid messages. Usually, every software package has its own message domain. The domain  name  is
used to determine the message catalog where a translation is looked up; it must be a non-empty string.

The current message domain is used by the gettext, ngettext, pgettext, npgettext functions, and by the dgettext, dcgettext, dngettext, dcngettext, dpgettext, dcpgettext, dnpgettext and dcnpgettext functions when called with a NULL domainname argument.

If domainname is not NULL, the current message domain is set to domainname.

If domainname is undefined, null, or empty string, the function returns the current message domain.

If successful, the textdomain  function  returns the current message domain, after possibly changing it. (ie. if you set a new domain, the
value returned will NOT be the previous domain).

## gettext (msgid)

Returns the translation for __MSGID__.  Example:

```javascript
alert(gt.gettext("Hello World!\n") );
```

If no translation can be found, the unmodified __MSGID__ is returned, i. e. the function can _never_ fail, and will _never_ mess up your
original message.

One common mistake is to interpolate a variable into the string like this:

```javascript
var translated = gt.gettext("Hello " + full_name);
```

The interpolation will happen before it's passed to gettext, and it's unlikely you'll have a translation for every "Hello Tom" and "Hello Dick"
and "Hellow Harry" that may arise.

Use `strargs()` (see below) to solve this problem:

```javascript
var translated = Gettext.strargs(gt.gettext("Hello %1"), [full_name] );
```

This is espeically useful when multiple replacements are needed, as they may not appear in the same order within the translation. As an English to French example:

```
Expected result: "This is the red ball"
English: "This is the %1 %2"
French:  "C'est le %2 %1"
Code: Gettext.strargs(gt.gettext("This is the %1 %2"), ["red", "ball"] );
```

(The example is stupid because neither color nor thing will get
translated here...).

## dgettext (textdomain, msgid)

Like gettext(), but retrieves the message for the specified __TEXTDOMAIN__ instead of the default domain.  In case you wonder what
a textdomain is, see above section on the textdomain() call.

## dcgettext (textdomain, msgid, category)

Like dgettext() but retrieves the message from the specified __CATEGORY__ instead of the default category `LC_MESSAGES`.

NOTE: the categories are really useless in javascript context. This is here for GNU Gettext API compatability. In practice, you'll never need
to use this. This applies to all the calls including the __CATEGORY__.

## ngettext(msgid, msgid_plural, count)

Retrieves the correct translation for __COUNT__ items.  In legacy software you will often find something like:

```javascript
alert(count + " file(s) deleted.\n" );
```

or

```javascript
printf(count + " file%s deleted.\n", $count == 1 ? '' : 's');
```

**NOTE:** javascript lacks a builtin printf, so the above isn't a working example_

The first example looks awkward, the second will only work in English and languages with similar plural rules. Before ngettext() was introduced, the best practice for internationalized programs was:

```javascript
if (count == 1) {
    alert(gettext("One file deleted.\n") );
} else {
    printf(gettext("%d files deleted.\n"), count );
}
```

This is a nuisance for the programmer and often still not sufficient for an adequate translation.  Many languages have completely different ideas on numerals. Some (French, Italian, etc) treat 0 and 1 alike, others make no distinction at all (Japanese, Korean, Chinese, ...), others have two or more plural forms (Russian, Latvian, Czech, Polish, etc). The solution is:

```javascript
printf(ngettext("One file deleted.\n",
                 "%d files deleted.\n",
                 count), argument to ngettext!
        count);          argument to printf!
```

In English, or if no translation can be found, the first argument (__MSGID__) is picked if `count` is one, the second one otherwise.

For other languages, the correct plural form (of 1, 2, 3, 4, ...) is automatically picked, too.  You don't have to know anything about the plural rules in the target language, ngettext() will take care of that.

This is most of the time sufficient but you will have to prove your creativity in cases like

```
"%d file(s) deleted, and %d file(s) created.\n"
```

That said, javascript lacks `printf()` support. Supplied with Gettext.js is the `strargs()` method, which can be used for these cases:

```javascript
Gettext.strargs(gt.ngettext("One file deleted.\n",
                              "%d files deleted.\n",
                              count), argument to ngettext!
                 count); argument to strargs!
```

**NOTE:** the variable replacement isn't done for you, so you must do it yourself as in the above.

## dngettext (textdomain, msgid, msgid_plural, count)

Like ngettext() but retrieves the translation from the specified textdomain instead of the default domain.

## dcngettext (textdomain, msgid, msgid_plural, count, category)

Like dngettext() but retrieves the translation from the specified category, instead of the default category `LC_MESSAGES`.

## pgettext (msgctxt, msgid)

Returns the translation of MSGID, given the context of MSGCTXT.

Both items are used as a unique key into the message catalog.

This allows the translator to have two entries for words that may translate to different foreign words based on their context. For example, the word "View" may be a noun or a verb, which may be used in a menu as File->View or View->Source.

```javascript
alert(pgettext("Verb: To View", "View"));
alert(pgettext("Noun: A View", "View"));
```

The above will both lookup different entries in the message catalog.

In English, or if no translation can be found, the second argument (__MSGID__) is returned.

## dpgettext (textdomain, msgctxt, msgid)

Like pgettext(), but retrieves the message for the specified __TEXTDOMAIN__ instead of the default domain.

## dcpgettext (textdomain, msgctxt, msgid, category)

Like dpgettext() but retrieves the message from the specified __CATEGORY__ instead of the default category `LC_MESSAGES`.

## npgettext (msgctxt, msgid, msgid_plural, count)

Like ngettext() with the addition of context as in pgettext().

In English, or if no translation can be found, the second argument (MSGID) is picked if __COUNT__ is one, the third one otherwise.

## dnpgettext (textdomain, msgctxt, msgid, msgid_plural, count)

Like npgettext() but retrieves the translation from the specified textdomain instead of the default domain.

## dcnpgettext (textdomain, msgctxt, msgid, msgid_plural, count, category)

Like dnpgettext() but retrieves the translation from the specified category, instead of the default category `LC_MESSAGES`.

## strargs (string, argument_array)

```
string : a string that potentially contains formatting characters.
argument_array : an array of positional replacement values
```

This is a utility method to provide some way to support positional parameters within a string, as javascript lacks a printf() method.

The format is similar to printf(), but greatly simplified (ie. fewer features).

Any percent signs followed by numbers are replaced with the corrosponding item from the __argument_array__.

Example:

```
var string = "%2 roses are red, %1 violets are blue";
var args   = new Array("10", "15");
var result = Gettext.strargs(string, args);
result is "15 roses are red, 10 violets are blue"
```

The format numbers are 1 based, so the first itme is %1.

A lone percent sign may be escaped by preceeding it with another percent sign.

A percent sign followed by anything other than a number or another percent sign will be passed through as is.

Some more examples should clear up any abmiguity. The following were called with the orig string, and the array as `Array("[one]", "[two]")` :

```
orig string "blah" becomes "blah"
orig string "" becomes ""
orig string "%%" becomes "%"
orig string "%%%" becomes "%%"
orig string "%%%%" becomes "%%"
orig string "%%%%%" becomes "%%%"
orig string "tom%%dick" becomes "tom%dick"
orig string "thing%1bob" becomes "thing[one]bob"
orig string "thing%1%2bob" becomes "thing[one][two]bob"
orig string "thing%1asdf%2asdf" becomes "thing[one]asdf[two]asdf"
orig string "%1%2%3" becomes "[one][two]"
orig string "tom%1%%2%aDick" becomes "tom[one]%2%aDick"
```

This is especially useful when using plurals, as the string will nearly always contain the number.

It's also useful in translated strings where the translator may have needed to move the position of the parameters.

For example:

```
var count = 14;
Gettext.strargs(gt.ngettext('one banana', '%1 bananas', count), [count] );
```

**NOTE:** this may be called as an instance method, or as a class method.

Instance method:

```javascript

var gt = new Gettext(params);
gt.strargs(string, args);
```

Class method:

```javascript
Gettext.strargs(string, args);
```
