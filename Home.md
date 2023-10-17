Welcome to the Tailwind sorter wiki!

## Integrating with IDEs / editors

There are several options to run the sorter from your IDE. All of them use some kind of a "watcher" - a background process that watches for file system changes and runs the script upon a change in a file. The watcher is sometimes integrated in the editor / IDE and there is one integrated in Ruby on Rails as well.

### Using the `listen` gem (Ruby on Rails, VSCode)

One option is to leverage the [listen gem](https://github.com/guard/listen) which is also by default available in Ruby on Rails. For example, in Ruby on Rails, you can add an [initializer](https://guides.rubyonrails.org/configuring.html#using-initializer-files) to watch for your views and run the sorter upon change:

```rb
# config/initializers/tailwind_sorter_listener.rb

if Rails.env.development?
  require "listen"
  require "tailwind_sorter"

  listener = Listen.to(Rails.root.join("app/views").to_s, only: /\.(slim|erb)$/) do |modified, added, removed|
    (modified + added).each do |changed_file|
      TailwindSorter::Sorter.run(changed_file)
    end
  end

  listener.start
end
```

For some editors / IDEs, this is all that is needed for the tailwind classes to be automatically sorted on save. For example, **VSCode** reflects external changes to editor files instantly. On the other hand, Rubymine et al [does not](https://intellij-support.jetbrains.com/hc/en-us/community/posts/4419958294802-How-to-auto-reload-file-after-external-changes) and you have to either use the _File ⟶ Reload All from Disk_ action (`ctrl + alt + y`) after saving a file or use a File watcher plugin instead of the listen gem / initializer, see below.

### Using file watchers integrated in Editors / IDEs

- [[RubyMine, IntelliJ, PHPStorm, …]]
- Please open up a PR / issue with a guide for your favorite editor if you like!

## Other stuff

- [[The config file explanation]]