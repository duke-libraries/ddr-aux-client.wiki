### Models

Using `DdrAux::Client::License` as an example.

get
```
> DdrAux::Client::License.get(4)
 => #<DdrAux::Client::License created_at=2015-09-10 20:40:09 UTC id=4 terms=nil title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" updated_at=2015-09-10 20:40:09 UTC url="https://creativecommons.org/publicdomain/zero/1.0/"> 
```
find (aliased as: `where`)
```
> DdrAux::Client::License.find(url: "https://creativecommons.org/publicdomain/zero/1.0/")
 => #<DdrAux::Client::License created_at=2015-09-10 20:40:09 UTC id=4 terms=nil title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" updated_at=2015-09-10 20:40:09 UTC url="https://creativecommons.org/publicdomain/zero/1.0/"> 

> DdrAux::Client::License.where(url: "https://creativecommons.org/publicdomain/zero/1.0/")
 => #<DdrAux::Client::License created_at=2015-09-10 20:40:09 UTC id=4 terms=nil title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" updated_at=2015-09-10 20:40:09 UTC url="https://creativecommons.org/publicdomain/zero/1.0/"> 
```
list (aliased as: `all`)
```
> DdrAux::Client::License.list
 => [#<DdrAux::Client::License id=1 title="Creative Commons Attribution 4.0 International" url="https://creativecommons.org/licenses/by/4.0/">, #<DdrAux::Client::License id=2 title="Creative Commons Attribution-NonCommercial 4.0 International" url="https://creativecommons.org/licenses/by-nc/4.0/">, #<DdrAux::Client::License id=3 title="Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International" url="https://creativecommons.org/licenses/by-nc-nd/4.0/">, #<DdrAux::Client::License id=4 title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" url="https://creativecommons.org/publicdomain/zero/1.0/">] 

> DdrAux::Client::License.all
 => [#<DdrAux::Client::License id=1 title="Creative Commons Attribution 4.0 International" url="https://creativecommons.org/licenses/by/4.0/">, #<DdrAux::Client::License id=2 title="Creative Commons Attribution-NonCommercial 4.0 International" url="https://creativecommons.org/licenses/by-nc/4.0/">, #<DdrAux::Client::License id=3 title="Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International" url="https://creativecommons.org/licenses/by-nc-nd/4.0/">, #<DdrAux::Client::License id=4 title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" url="https://creativecommons.org/publicdomain/zero/1.0/">] 
```



### Admin Sets

List admin sets
```
> DdrAux::Client.admin_sets
 => [{"id"=>1, "code"=>"dvs", "title"=>"Data and Visualization Services", "created_at"=>"2015-09-15T16:15:58.514Z", "updated_at"=>"2015-09-15T16:15:58.514Z"}, {"id"=>2, "code"=>"dc", "title"=>"Digital Collections", "created_at"=>"2015-09-15T16:16:06.096Z", "updated_at"=>"2015-09-15T16:16:06.096Z"}, {"id"=>3, "code"=>"nescent", "title"=>"NESCent: National Evolutionary Synthesis Center", "created_at"=>"2015-09-15T16:16:13.112Z", "updated_at"=>"2015-09-15T16:16:13.112Z"}] 
```
Get admin set by code
```
> DdrAux::Client.admin_set(code: "dc")
 => {"id"=>2, "code"=>"dc", "title"=>"Digital Collections", "created_at"=>"2015-09-15T16:16:06.096Z", "updated_at"=>"2015-09-15T16:16:06.096Z"} 
```
Get admin set by ID
```
> DdrAux::Client.admin_set(1)
 => #<DdrAux::Client::AdminSet code="dc" created_at=2015-09-16 00:56:34 UTC id=1 title="Digital Collections" updated_at=2015-09-16 00:56:34 UTC>
```

### Licenses

Get license by ID
```
> DdrAux::Client.license(4)
 => #<DdrAux::Client::License created_at=2015-09-10 20:40:09 UTC id=4 terms=nil title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" updated_at=2015-09-10 20:40:09 UTC url="https://creativecommons.org/publicdomain/zero/1.0/"> 
```
Get license by URL
```
> DdrAux::Client.license(url: "https://creativecommons.org/publicdomain/zero/1.0/")
 => #<DdrAux::Client::License created_at=2015-09-10 20:40:09 UTC id=4 terms=nil title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" updated_at=2015-09-10 20:40:09 UTC url="https://creativecommons.org/publicdomain/zero/1.0/"> 
```
List licenses
```
> DdrAux::Client.licenses
 => [#<DdrAux::Client::License id=1 title="Creative Commons Attribution 4.0 International" url="https://creativecommons.org/licenses/by/4.0/">, #<DdrAux::Client::License id=2 title="Creative Commons Attribution-NonCommercial 4.0 International" url="https://creativecommons.org/licenses/by-nc/4.0/">, #<DdrAux::Client::License id=3 title="Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International" url="https://creativecommons.org/licenses/by-nc-nd/4.0/">, #<DdrAux::Client::License id=4 title="Creative Commons 1.0 Universal (CC0 Public Domain Dedication)" url="https://creativecommons.org/publicdomain/zero/1.0/">] 
```