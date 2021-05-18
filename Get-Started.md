# Get Started

## Linux

```sh
mkdir new-project && cd new-project
zig init-exe
```

You now have two ways to install zgt for your projects: zigmod or manually.

### Using zigmod
If you want to use the [zigmod](https://github.com/nektro/zigmod) package manager, you can then execute the following commands:
```sh
zigmod init
```
Then open in any editor the newly generated `zig.mod` file and add in dependencies:
```yaml
dependencies:
    - src: git https://github.com/zenith391/zgt
      version: commit-4cae2ea
```

And then you can run this command to fetch all dependencies:
```sh
zigmod fetch
```
Don't forget to follow the instructions on the [zigmod wiki](https://github.com/nektro/zigmod/blob/master/docs/commands/fetch.md#adding-depszig-to-your-buildzig) to change `build.zig`