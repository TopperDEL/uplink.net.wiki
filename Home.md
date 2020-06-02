# Introduction
This wiki should help you get started with Storj/Tardigrade and the uplink.NET-library.

# First steps
Create a new project (supported are NetFramework, NetCore, UWP, Linux, Xamarin.MacOS, Xamarin.Android, Xamarin.iOS and the Uno-Platform) and add the "uplink.NET"-Nuget to the project.

To use the library you need an account on a Storj/Tardigrade-satellite or a local storj-sim-environment. See [tardigrade.io](https://tardigrade.io) for further info.
If you have access to a satellite, create a new project and API key.

Then you'll need to init uplink.NET like this. First, init a Scope using your API-Key, your satellite-address, your encryption secret and a temp-path to use:

```cs
Access.SetTempDirectory(System.IO.Path.GetTempPath());
_access = new Access("YOUR_SATELLITE_URL_WITH:PORT_HERE", "YOUR_API_KEY_HERE", "YOUR_PESONAL_ENCRYPTION_KEY");
```

You might also get an access by providing an access grant:
```cs
_access = new Access("YOUR_SERIALISED_ACCESS_GRANT");
```

Then you'll be able to use the BucketService and the ObjectService like this:
```cs
var bucketService = new BucketService(_access);
ListBucketsOptions listOptions = new ListBucketsOptions();
var buckets = await bucketService.ListBucketsAsync(listOptions);
```
To add a new bucket, use the CreateBucket-Method:
```cs
var bucketInfo = await bucketService.CreateBucketAsync("mybucket");
```

Listing, uploading and downloading of objects (i.e. binary data) works through the ObjectService. The following code would open a bucket "testbucket" and list all objects within the bucket:
```cs
var bucketService = new BucketService(_access);
var bucket = await bucketService.GetBucketAsync("testbucket");

var objectService = new ObjectService(_access);
var objects = await objectService.ListObjectsAsync(bucket, new ListObjectsOptions());
foreach (var obj in objects.Items)
{
     //work with the objects
}
```

To download the object "test.jpg" from "testbucket" using the open bucket do the following:
```cs
var downloadOperation = objectService.DownloadObjectAsync(bucket, "test.jpg", new DownloadOptions(), false);
downloadOperation.DownloadOperationProgressChanged += //add event handler
await downloadOperation.StartDownloadAsync();
```

The same would be for an upload.