### See: [ChrisBeach.co.uk](http://www.chrisbeach.co.uk)

Thanks to [fontawesome](https://fontawesome.com)


### Videos and the CDN

`video.chrisbeach.co.uk` is a Bunny CDN pull zone whose origin is the `/space-adventure` folder of this site only.
`space-adventure/agent-control` is a link to `agent-control/video`, so that post's films are served as
`https://video.chrisbeach.co.uk/agent-control/<file>`. The CDN keeps a file for 30 days: after replacing one,
raise the `?v=` number on its address in the page.
