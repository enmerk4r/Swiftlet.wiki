## Deploying to Yak

### Building the package
1. Create a new folder in the `\Yak` directory following the existing naming convention (for instance, `dist-0.1.9`).
2. Copy the dlls that need to be distributed to the folder you just created.
3. Copy the `manifest.yml` file from any previous distribution. Copying from the latest distribution is probably the safest
4. Open the manifest in the text editor, update the `version` field, hit "save".
5. Open the Command Prompt inside of your distribution directory and run: `"C:\Program Files\Rhino 7\System\Yak.exe" build`. This will generate the Rhino 6 `.yak` package file.
7. Make a copy of the Yak package and rename it to `swiftlet-x.x.x-rh7_0-any.yak`, where `x.x.x` is your version number. This is the Rhino 7 package.
8. Change the file extension of the Rhino 6 package to `.zip`, open it and delete the Newtonsoft DLL, since it is shipped with Rhino 6 and we don't want to inadvertently cause conflicts. Rhino 7 package, however, does require that dll to be present.
9. Save the ZIP file and then rename it back to `.yak`.

### Pushing to the Server
1. Run `"C:\Program Files\Rhino 7\System\Yak.exe" login` and sign in.
2. Run `"C:\Program Files\Rhino 7\System\Yak.exe" push swiftlet-x.x.x-rh6_18-any.yak`. Make sure to modify the package name to match the package you've built.
3. Run `"C:\Program Files\Rhino 7\System\Yak.exe" push swiftlet-x.x.x-rh7_0-any.yak`. Make sure to modify the package name to match the package you've built.
4. Check that everything went well by running `"C:\Program Files\Rhino 7\System\Yak.exe" search --all --prerelease swiftlet`.

### Housekeeping
Just to keep things neat, I recommend creating a GitHub release and adding the Yak package to it for record-keeping.