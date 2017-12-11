1. Go to `lib/invoicexpress/version.rb` and increment `Invoicexpress::VERSION`.

2. After you've updated the gemspec, you can build a gem from it using:
```gem build invoicexpress.gemspec```.

The result should be something like this:

```
Successfully built RubyGem
Name: invoicexpress
Version: 0.1.8
File: invoicexpress-0.1.8.gem
```

So we can run ```gem push <File>```.

Using the example, you'll run ```gem push invoicexpress-0.1.8.gem ```. 

[Publishing your gem] (http://guides.rubygems.org/publishing/#publishing-to-rubygemsorg) (RubyGems.org documentation)