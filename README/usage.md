Import the module in the site's configuration, and name the list to subscribe to, by its token in GetResponse:

```yaml
module:
  imports:
    - path: github.com/faetools/module-getresponse
params:
  getresponse:
    listToken: abcde
```

Then put a form on a page. Mind the slash at the end where nothing is between the tags; what is, comes before the fields:

```go-html-template
{{< getresponse/form />}}

{{< getresponse/form firstName=true submit="I'm in!" thankYouURL="/thank-you" >}}
Get our **newsletter** every week.
{{< /getresponse/form >}}
```

After subscribing, visitors go to the page at `/please-confirm-your-email`, so the site should have one, or to the one `thankYouURL` gives.

With `id`, the shortcode places a form designed in GetResponse instead. For that one, the site has to load GetResponse's script itself.
