Helper for building a go port's `$GH_TUPLE` from a `glide.lock` file.  This was used to generate
[sysutils/choria's GH_TUPLE](https://github.com/smortex/puppet5/blob/8b2429c2e4c51f300e358cbf98b9f5add63e45fe/sysutils/choria/Makefile#L20-L48).

```ruby
#!/usr/bin/env ruby

require 'yaml'

tuples = []

yaml = YAML.load_file('glide.lock')
yaml['imports'].each do |h|
  domain, user, project = h['name'].split('/')

  if project.nil? && domain == 'gopkg.in' && user == 'yaml.v2'
    gh_user = 'go-yaml'
    project = 'yaml.v2'
    user = ''
    gh_project = 'yaml'
  end

  group = "#{user}#{project}".gsub(/[-\.]/, '')

  gh_user ||= user

  if domain == 'golang.org'
    gh_user = 'golang'
    group = "golang#{project}"
  end

  gh_project ||= if user == 'alecthomas' && project == 'kingpin.v2'
                   'kingpin'
                 else
                   project
                 end

  # FIXME: needed for choria <= 0.0.5
  next if gh_user == 'nats-io' && gh_project == 'nats'

  tuples << "#{gh_user}:#{gh_project}:#{h['version']}:#{group}/src/#{domain}/#{user}/#{project}".gsub('//', '/')
end

puts "GH_TUPLE+=\t#{tuples.join(" \\\n\t\t")}"
```