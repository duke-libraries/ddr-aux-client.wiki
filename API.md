### Admin Sets

```ruby
> DdrAux::Client.admin_sets
 => [{"id"=>1, "code"=>"dvs", "title"=>"Data and Visualization Services", "created_at"=>"2015-09-15T16:15:58.514Z", "updated_at"=>"2015-09-15T16:15:58.514Z"}, {"id"=>2, "code"=>"dc", "title"=>"Digital Collections", "created_at"=>"2015-09-15T16:16:06.096Z", "updated_at"=>"2015-09-15T16:16:06.096Z"}, {"id"=>3, "code"=>"nescent", "title"=>"NESCent: National Evolutionary Synthesis Center", "created_at"=>"2015-09-15T16:16:13.112Z", "updated_at"=>"2015-09-15T16:16:13.112Z"}] 

> DdrAux::Client.admin_set(code: "dc")
 => {"id"=>2, "code"=>"dc", "title"=>"Digital Collections", "created_at"=>"2015-09-15T16:16:06.096Z", "updated_at"=>"2015-09-15T16:16:06.096Z"} 
```

### Licenses

