## Props

* view - which view to load, default: 'devices'
* cameras - empty array to hold list of camera devices
* resolution: null - define a custom video resolution

## Mounted

### this.initDevices()

This determines the devices available to the browser and loads the device list.
If only one device is available it is automatically selected.

## Components
We only need to load the top level components for each input method, those components will use additional shared components to create the views.

### FileUploader

## Methods

### async initDevices() 

* Use legacy media device support if needed.
* Test video support
* Load available cameras


Supports uploading local files of any kind.

### Recorder

Allows recording live video, taking snapshots and recording audio.

### ScreenCapture

Provides the ability to record video and take snapshots of computer screens.

## Data
* view: 'devices' - Sets the default view to the devices view.
* cameras: [] - Array of camera devices found
* deviceId: null - The current selected camnera device id
* user: {} - Amplify user
