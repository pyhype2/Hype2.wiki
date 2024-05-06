Virtio is a toolbox to make Windows compatible with Virtualization.

In Hype², when you specify that you are using a Windows OS, it will mount this Virtio ISO to the Virtual Machine.

## Download Virtio

You can find all Virtio ISO in this link :

[https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/)

You will have to put this ISO in :

```
<hype²_folder>/storage/win/
```

## Configuration

You must also configure the virtio version in the *config.py* file

```
virtuo_file='virtio-win-0.1.229.iso'
```


For more info, you can also read : [https://developer.ibm.com/articles/l-virtio/](https://developer.ibm.com/articles/l-virtio/)