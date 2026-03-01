# My Build

## Step 1 - Source Tarball

Generate a source tarball from the repository.

```bash
git archive --format=tar.gz -o mybuild/snapcast.tar.gz --prefix=snapcast/ HEAD
```

## Step 2 - Build the Build Container

```bash
cd my-build
podman build -t snapcast-build .
```

## Step 3 - Enter the Container and Build

```bash
podman run -it --name=snapcast-build snapcast-build

# now, inside the container
mkdir src/snapcast/build
cd src/snapcast/build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . -j7

# can exit the container now
```

## Step 4 - Retrieve the Binaries

```bash
podman cp snapcast-build:/home/mybuild/src/snapcast/bin ..
```

The binaries are now available in `<repo>/bin`, as if they were built locally.

## Step 5 - Cleanup

```bash
podman rm snapcast-build
podman rmi snapcast-build
```
