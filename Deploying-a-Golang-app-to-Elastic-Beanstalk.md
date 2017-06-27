
#### 0.go-get
``` bash
#!/bin/bash
#
#	Get dependencies
#
unset GOROOT
GOPATH=${GOPATH}:$(cd $(dirname $0); pwd)
echo '$' export GOPATH=${GOPATH}

echo '$' go get tooltwist.com/authservice tooltwist.com/authserviced
exec     go get tooltwist.com/authservice tooltwist.com/authserviced
```

#### 0.go-build

``` build
#!/bin/bash
#
#	Get dependencies
#
unset GOROOT
GOPATH=${GOPATH}:$(cd $(dirname $0); pwd)
echo '$' export GOPATH=${GOPATH}

echo '$' go build tooltwist.com/authservice tooltwist.com/authserviced
exec     go build tooltwist.com/authservice tooltwist.com/authserviced
```

#### build.sh

``` bash
echo "GETTING GO PACKAGES..."
./0.go-get

echo "BUILDING GO APPLICATION..."
./0.go-build
```


#### Buildfile

``` yaml
make: ./build.sh
```



#### Procfile
``` yaml
web: bin/authserviced
```


#### zip-for-elastic-beanstalk.sh
``` bash
#!/bin/bash
#
#	This command will zip up the contents of this project, and place the zip file on the Desktop
#
LOCATION=~/Desktop
PROJECT=authservice

# Find the next version number
cnt=1
while true ; do
	filename=${LOCATION}/eb-${PROJECT}-${cnt}.zip
	[ ! -r ${filename} ] && break;
	cnt=`expr $cnt + 1`
done
echo Creating file ${filename}

# Now zip up the file
zip -r -X ${filename} \
	.ebextensions/ \
	.elasticbeanstalk/ \
	_certs \
	0.go-build \
	0.go-get \
	Buildfile \
	Procfile \
	build.sh \
	data-dir \
	src


status=$?

# Exit with the same status as the zip command
echo Package is ${filename}
exit $status
```


## References
[[Deploying a NodeJS app to Elastic Beanstalk]]  
[Installing files from the EB S3 Bucket](https://forums.aws.amazon.com/thread.jspa?threadID=137136)


