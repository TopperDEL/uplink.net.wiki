_This documentation is currently work in progress_

# Basic terminology
This section describes some words in the context of the library and Storj DCS, so we all know what we are talking about.
## Access
An access defines, where and what can be seen and done in the Storj-network. An access can either be provided as a combination of satellite-address, API-key and secret or by providing a serialised access grant containing that info. An access grant also includes which paths (prefixes) and which permissions (read, write, list, delete) apply.
## Bucket
A bucket is the "root", kind of like a hard-drive. You can have multiple buckets in a project where each bucket is completely separate from the others. All object-based operations except "MoveObject" operate only in one specific bucket.
A bucket needs to have a name that is S3-compliant. The following rules apply:
* Bucket names must be between 3 and 63 characters long.
* Bucket names can consist only of lowercase letters, numbers, dots (.), and hyphens (-).
* Bucket names must begin and end with a letter or number.
## Object
An object is any kind of binary data with arbitrary sizes, that you can upload and download using a unique [key](https://github.com/TopperDEL/uplink.net/wiki/Documentation#key). As the Storj DCS-network uses segmend-sizes of 64MB, it is best to have objects with that size (or multiples of it). But you can always upload any amount of data. Be aware, though, that there is an object-based accounting in place - so reducing the overall amount of objects in your application-design is recommended.
## Key
An [object](https://github.com/TopperDEL/uplink.net/wiki/Documentation#object) is uniquely defined by a key. A key can be seen as a filepath with a folder-like structure, e.g. "World/Europe/France/Paris". Every object needs a key. You can query a bucket to list all keys with a specific prefix - e.g. "World/Europe/France" would list all cities in France.
# Namespace-structure
The following namespaces contain relevant classes:
* uplink.NET.Models: contains all models
* uplink.NET.Services: contains all service classes
* uplink.NET.Interfaces: contains all interfaces (helpful for testing and mocking interactions with uplink.NET)
* uplink.SWIG: contains auto-generated objects, that you should not need - so simply ignore that one :)
# Getting access
For all operations on the Storj DCS network you need an "access". This can either be a serialized access grant, that contains all info. Or it could be a combination of satellite-address, API-key and secret.

In most cases you will have an access grant, that you [have generated yourself](https://docs.storj.io/dcs/getting-started/quickstart-uplink-cli/uploading-your-first-object/create-first-access-grant). In this case generate an access like this:
```cs
var access = new Access("YOUR_ACCESS_GRANT");
```

If you are using an API-key you can generate the access like this:
```cs
var access = new Access("SATELLITE_ADDRESS:PORT", "APIKEY", "SECRET");
```
Be careful: using this to create an access takes a bit more time as the system has to calculate some internal keys again, which takes a little more time. A serialized access grant contains that information already.

In both cases you can provide an optional "Config"-object. A config option contains properties to set the temp-directory, a timeout value and a UserAgent. The latter can be used to give attribution to Open-Source-Software. More info can be found [here](https://www.storj.io/partners).

# BucketService and ObjectService
To make use of your access you need instances of a BucketService and an ObjectService. Both can be found in the uplink.NET.Services-namespace. Simply create an instance by providing your previously generated access-object:
```cs
var bucketService = new BucketService(access);
var objectService = new ObjectService(access);
```
# Creating buckets
You can create a bucket simply by calling CreateBucket() on the BucketService:
```cs
await bucketService.CreateBucketAsync("mybucket");
```

If the bucket might or might not exist, you could either check its existance by calling "GetBucket()" before - or you could make use of "EnsureBucket()":
```cs
await bucketService.EnsureBucketAsync("mybucket");
```
# Listing buckets
You can list all buckets, that your access grants you permission to, by calling:
```cs
ListBucketsOptions listOptions = new ListBucketsOptions();
var buckets = await bucketService.ListBucketsAsync(listOptions);
foreach (var bucket in buckets.Items)
{
     //work with the bucket
}
```

By utilising the ListBucketsOptions you could start listing at a specific "cursor".
# Deleting buckets
To delete a bucket simply call "DeleteBucket()":
```cs
var buckets = await bucketService.DeleteBucketAsync("mybucket");
```

That only works for empty buckets! Either remove all existing objects before removing the bucket or call "DeleteBucketWithObjectsAsync()":
```cs
var buckets = await bucketService.DeleteBucketWithObjectsAsync("mybucket");
```
# Uploading objects
# Uploading objects in the background
# Listing objects
# Downloading objects
# Deleting objects
# Moving/renaming objects