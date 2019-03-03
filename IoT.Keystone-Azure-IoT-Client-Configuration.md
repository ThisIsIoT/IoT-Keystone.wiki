
| device |
| --- |
| IoT.Keystone Innovator Board - Certified for Azure IoT variant |

Configure the IoT.Keystone Innovator Board - _Certified for Azure IoT variant_ - to deliver sensor data securely to your Azure IoT Hub.
===
---

# Table of Contents

-   [Introduction](#Introduction)
-   [Step 1: Prerequisites](#Prerequisites)
-   [Step 2: Prepare your Device](#PrepareDevice)
-   [Step 3: Provision the Device](#Provision)
-   [Tips](#tips)
-   [Next Steps](#NextSteps)


<a name="Introduction"></a>
# Introduction

IoT.Keystone is the easiest way to get sensor data to your Azure IoT Hub instance.

Unlike most other development boards, your IoT.Keystone Certified for Azure IoT variant of the IoT.Keystone Innovator Board does not require any coding, building or loading of firmware! No downloading of toolchains and build tools.  It has never been easier to securely move sensor data to the cloud. 

All you'll need to do is provision the device with elements of the connection string.   Unbox, plug the board into a free USB port on your PC, connect your terminal emulator and input your connection string elements using the board's built-in console configuration system, as described below.

**About this document**

This document describes how to connect the IoT.Keystone Innovator Board Certified for Azure IoT device running the pre-loaded firmware. This multi-step process includes:
-   Configuring Azure IoT Hub
-   Registering your IoT device
-   Provisioning your IoT device's connection string 

<a name="Prerequisites"></a>
# Step 1: Prerequisites

You should have the following items ready before beginning the process:

-   Terminal emulator such as PuTTy or TeraTerm.  Ensure your terminal is configured to send Line Feed (LF), or CR+LF at the end of each command you type in.
-   [Setup your IoT hub](https://github.com/Azure/azure-iot-device-ecosystem/blob/master/setup_iothub.md)

# Step 2: Access the serial shell and get the device ID.

You can use any device ID when you create a new device in Azure IoT Hub, but we require using the device's unique "DevEUI" string, consisting of 16 hex-chars representing an 8 byte unique ID, when connecting an IoT.Keystone Innovator Board.

On the console, type "identify" to get the Device ID (DevEUI) string:
``` 
#0012.4b00.18a7.f322> identify
DevEUI: 00124B0018A7F322
#0012.4b00.18a7.f322>
```

-   [Create your device and get its connection string](https://github.com/Azure/azure-iot-device-ecosystem/blob/master/manage_iot_hub.md).  

In this example, you should use "00124B0018A7F322" as the device ID! 

The connection string will look like (for example):

`HostName={your hub ID}.azure-devices.net;DeviceId={Your Device ID};SharedAccessKey={Your Shared Access Key}`

Isolate these 2 important elements of the connection string as these will be used to provision your IoT.Keystone board for your Azure IoT Hub:

1. {your hub ID}.  Example: `contoso`.
2. {your shared access key}.  Example: `ABCaoxABCDK85/peABC1105yjxFt6hABCDEFGHIJZZQ=`

    
### Provision the 3 connection string elements

``` 
#0012.4b00.18a7.f322> azure set hub contoso
OK
#0012.4b00.18a7.f322> azure set key ABCaoxABCDK85/peABC1105yjxFt6hABCDEFGHIJZZQ=
OK
#0012.4b00.18a7.f322> azure set
Azure IoT Connection Settings:
Hub: contoso.azure-devices.net
Port: 8883
SAS Token: SharedAccessSignature sr=contoso.azure-devices.net%2Fdevices%00124B0018A7F322&sig=ABCDEFGABCDEFGPxZqZafbg%2FwX6l8z%2Bo%2F7hU%3D&se=1581986104
```

The IoT.Keystone provisioning process accepts the (secret) shared access key.  This key is never transmitted to the IoT Hub.  Rather, a SAS token is generated and this is what is sent in the MQTT connection request, and printed to the console when requested.  The SAS token is bound to your hub and device ID, and is valid for 365 days from when the key was command `azure set key`.

### 3.2.1 Build the samples:

-   Build the SDK using following command. If you are facing any issues during build.

        sudo ./azure-iot-sdk-c/build_all/linux/build.sh | tee LogFile.txt
    
    ***Note:*** *LogFile.txt in above command should be replaced with a file name where build output will be written.*
    
    *build.sh creates a folder called "cmake" under "~/azure-iot-sdk-c/". Inside "cmake" are all the results of the compilation of the complete software.*


<a name="Step-3-3-Run"></a>
## 3.3 Run and Validate the Samples

In this section you will run the Azure IoT client SDK samples to validate
communication between your device and Azure IoT Hub. You will send messages to the Azure IoT Hub service and validate that IoT Hub has successfully receive the data. You will also monitor any messages send from the Azure IoT Hub to client.

### 3.3.1 Send Device Events to IOT Hub:

-   Run the sample by issuing following command.    

		azure-iot-sdk-c/cmake/iotsdk_linux/iothub_client/samples/iothub_ll_telemetry_sample/iothub_ll_telemetry_sample


### 3.3.2 Receive messages from IoT Hub

-   Run the sample by issuing following command.

		azure-iot-sdk-c/cmake/iotsdk_linux/iothub_client/samples/iothub_ll_c2d_sample/iothub_ll_c2d_sample
		

<a name="NextSteps"></a>
# Next Steps

You have now learned how to run a sample application that collects sensor data and sends it to your IoT hub. To explore how to store, analyze and visualize the data from this application in Azure using a variety of different services, please click on the following lessons:

-   [Manage cloud device messaging with iothub-explorer]
-   [Save IoT Hub messages to Azure data storage]
-   [Use Power BI to visualize real-time sensor data from Azure IoT Hub]
-   [Use Azure Web Apps to visualize real-time sensor data from Azure IoT Hub]
-   [Weather forecast using the sensor data from your IoT hub in Azure Machine Learning]
-   [Remote monitoring and notifications with Logic Apps]   

[Manage cloud device messaging with iothub-explorer]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-explorer-cloud-device-messaging
[Save IoT Hub messages to Azure data storage]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-store-data-in-azure-table-storage
[Use Power BI to visualize real-time sensor data from Azure IoT Hub]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-live-data-visualization-in-power-bi
[Use Azure Web Apps to visualize real-time sensor data from Azure IoT Hub]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-live-data-visualization-in-web-apps
[Weather forecast using the sensor data from your IoT hub in Azure Machine Learning]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-weather-forecast-machine-learning
[Remote monitoring and notifications with Logic Apps]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-monitoring-notifications-with-azure-logic-apps
[setup-devbox-linux]: https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/devbox_setup.md
[lnk-setup-iot-hub]: ../../setup_iothub.md
[lnk-manage-iot-hub]: ../../manage_iot_hub.md