### [Remove dangling docker images](https://gist.github.com/anildigital/862675ec1b7bccabc311)
```
$docker rmi $(docker images -q -f dangling=true)
$docker rmi $(docker images --quiet --filter "dangling=true")
$docker images -qf dangling=true | xargs docker rmi
$docker images --quiet --filter=dangling=true | xargs --no-run-if-empty docker rmi -f
```