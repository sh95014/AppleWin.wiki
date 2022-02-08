

### What's an easy way to log calls to a method?

```
    NSLog(@"%s", __PRETTY_FUNCTION__);
```

### How do I load a SF Symbol?

```
    [NSImage imageWithSystemSymbolName:@"..." accessibilityDescription:@""]
```

### How do I convert a bitmap into a PNG?

```
    NSImage *image = [[NSImage alloc] initWithData:[NSData dataWithBytes:buffer length:bufferSize]];
    CGImageRef cgRef = [image CGImageForProposedRect:NULL context:nil hints:nil];
    NSBitmapImageRep *newRep = [[NSBitmapImageRep alloc] initWithCGImage:cgRef];
    [newRep setSize:[image size]];
    NSData *pngData = [newRep representationUsingType:NSBitmapImageFileTypePNG properties:@{}];
```

### How do I play a system sound?

```
    [[NSSound soundNamed:@"Blow"] play];
```

### How do I duplicate a `NSView` based on a template?

```
    NSError *error;
    NSView *templateView;
    NSData *archive = [NSKeyedArchiver archivedDataWithRootObject:templateView requiringSecureCoding:NO error:&error];
    ...
    NSKeyedUnarchiver *unarchiver = [[NSKeyedUnarchiver alloc] initForReadingFromData:archive error:&error];
    unarchiver.requiresSecureCoding = NO;
    NSView *duplicateView = [unarchiver decodeObjectForKey:NSKeyedArchiveRootObjectKey];
```

### How do I kill the app when the last window is closed?

```
    - (BOOL)applicationShouldTerminateAfterLastWindowClosed:(NSApplication *)sender {
        return YES;
    }
```

### How do I restrict what types of files `NSOpenPanel` can open?

```
    - (BOOL)panel:(id)sender shouldEnableURL:(NSURL *)url;
```

### How do I know if a URL points a directory?

```
    NSNumber *isDirectory;
    ([url getResourceValue:&isDirectory forKey:NSURLIsDirectoryKey error:nil] && [isDirectory boolValue])
```

### How do I know if the Caps Lock key was pressed?

```
    - (void)flagsChanged:(NSEvent*)event {
        if (event.keyCode == kVK_CapsLock) {
````

### How do I know if the Control key was pressed?

```
    - (void)keyDown:(NSEvent *)event {
        if (event.modifierFlags & NSEventModifierFlagControl) {
```


### Where can I store some context in an `NSMenuItem`?

### How do I make a window resize based on the contents of its panes, such as in preferences?

```
    - (void)viewDidLoad {
        ...
        self.preferredContentSize = self.view.frame.size;
```

### How do I not actually destroy a window when the user clicks the close button?

```
    - (BOOL)windowShouldClose:(NSWindow *)sender {
        [self.window orderOut:sender];
        return NO;
    }
```

### How do I instantiate the contents of a storyboard?

```
    NSStoryboard *storyboard = [NSStoryboard storyboardWithName:@"..." bundle:nil];
    UIViewController controller = [storyboard instantiateInitialController];
    [controller showWindow:sender];
```

