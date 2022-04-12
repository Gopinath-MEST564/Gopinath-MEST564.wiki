# Read Data from Kepware
1. Create a Form in Process Designer with label and Button
2. Add LiveDataControl to Form 

![image](https://user-images.githubusercontent.com/101785012/161950082-abf6b243-6e15-4e7e-a600-a5551a698093.png)

3. Go to the LiveDataControl property page 
![image](https://user-images.githubusercontent.com/101785012/161962125-0f6ec142-9ed8-41c1-866d-32123d3baf01.png)
4. Click on Add server and select the server list 

![image](https://user-images.githubusercontent.com/101785012/161962449-7f6b3214-fb35-452e-ae5d-4013c66d3d51.png)

![image](https://user-images.githubusercontent.com/101785012/161962489-ff17258a-7020-4d96-9c55-cc7600e4631d.png)

5. Click on Add Group and create a new group

![image](https://user-images.githubusercontent.com/101785012/161962637-d8aa293a-8142-45bd-95a9-17954bdea95c.png)

6. Click on Add item(s) and select the tag you wanted to read 

![image](https://user-images.githubusercontent.com/101785012/161962926-1cd641a8-a599-43bf-96e5-a94e969945a1.png)

7. Now go to the form(scripts) pane, and start typing the code to fetch the data from Kepware

### Read function (form)
```    
function readTagValuesFromGroup(liveDataControl, varGroupName) 
{
        catch (Exception, function(e) {
            handleException(e, "functions", "readTagValuesFromGroup(" +liveDataControl + "," + varGroupName + ")")
        })
        group = null
        servers = liveDataControl.getServers()
        serverCount = servers.length
        println(servers)
        println(serverCount)
        for (i = 0; i < serverCount; i++) {
            group = servers[i].getGroup(varGroupName)
            println(servers[i])
            if (group != null)
                break
        }
        if (group == null) {
            return null
        }
        items = group.getItems()
        itemArray = items.getItems()
        println(items)
        println(itemArray)
        LiveDataSource = class com.rockwell.livedata.LiveDataSource
        itemData = group.syncRead(LiveDataSource::OPCDevice, itemArray)
        return itemData
    }
```
### Button Action
```
itemData = readTagValuesFromGroup(liveDataControl1,"ReadGroup01")
println(itemData)
if(itemData != null)
    {
        value = itemData[0].getValue()
        if(value == null)
            value = ""
            lblReadData.setText(value.toString())
    }
```

Run the code in Process designer -> click on Button -> you can see the data value from Kepware in the label 

![image](https://user-images.githubusercontent.com/101785012/161966532-17751993-622d-4cc1-85af-5fb31baa9661.png)

![image](https://user-images.githubusercontent.com/101785012/161971523-3cb37fe8-701e-4e63-af2d-ad0c31446d2d.png)


# Write Data to Kepware

## Write a single tag into Kepware at the same time 

1. Create a Form in Process Designer with a text box and Button
2. Add LiveDataControl to Form -> Add Server -> Add Group -> Add Items (refer above)

![image](https://user-images.githubusercontent.com/101785012/161973981-b33180ec-d16c-453d-9c2b-c37a64d2344a.png)

3. Now go to the form(scripts) pane, and start typing the code to fetch the data from Kepware



### Write function (form)
```
    function writeValueToLiveData(varLiveDataControl, varGroup, varValue) {
        catch (Exception, function(e) {
            handleException(e, "Subroutine : srt_LiveDataFunctions", "writeValueToLiveData(" + varLiveDataControl + " , " + varGroup + " , " + varValue + ")")
        })


        servers = varLiveDataControl.getServers()
        lvdGroup = servers[0].getGroup(varGroup)
        lvdItems = lvdGroup.getItems()
        println(lvdItems)
        lvItems = lvdItems.getItems()
        println(lvItems)
        lvdGroup.asyncWrite(lvItems, varValue)
    } 
```
### Button Action
```
array = createArray(1)
array[0] = edit1.getText()

writeValueToLiveData(liveDataControl1,"WriteGroup02",array)
```
Run the code in Process designer -> click on Button -> you can see the data value from Kepware in the label 

![image](https://user-images.githubusercontent.com/101785012/161975240-31de4262-dcd5-4915-ac2e-9234b2bf8ba9.png)

![image](https://user-images.githubusercontent.com/101785012/161975307-fd3e6920-dbc7-4c3c-8f9e-dd947e62424c.png)

![image](https://user-images.githubusercontent.com/101785012/161977007-64cb6bcb-bcfb-4cec-9c81-b778369e967e.png)

## Write two tags into Kepware at the same time 

1. Follow same steps as above 
2. Add two LiveDataControl to Form -> Add Server -> Add Group -> Add Items (refer above)

![image](https://user-images.githubusercontent.com/101785012/161977778-d5f21609-dcf8-4fca-a0e5-3853d9a880c8.png)

3. Now go to the form(scripts) pane, and start typing the code to fetch the data from Kepware

### Write function (form)
```
    function writeValueToLiveData(varLiveDataControl, varGroup, arrayTags, arrayValue) {
        catch (Exception, function(e) {
            println(e)
        })

        servers = varLiveDataControl.getServers()
        lvdGroup = servers[0].getGroup(varGroup)
        lvdItems = lvdGroup.getItems()
        lvItems = lvdItems.getItems()

        itemsToWrite = createArray(arrayTags.length)
        for (i = 0; i < arrayTags.length; i++) {
            foreach lvItem(lvItems) {
                if (lvItem.getName().equals(arrayTags[i])) {
                    itemsToWrite[i] = lvItem
                    break
                }
            }
        }

        lvdGroup.asyncWrite(itemsToWrite, arrayValue)
    }
```
### Button Action 
```
arrayTags = createArray(2)
arrayValue = createArray(2)
arrayTags[0] = "Channel2.Device1.Global.Test_3.DATA"
arrayValue[0] = "test01-gopi"
arrayTags[1] = "Channel2.Device1.Global.VINNumber.DATA"
arrayValue[1] = 45637
writeValueToLiveData(liveDataControl1, "WriteGroup02", arrayTags, arrayValue)
```

Run the code in Process designer -> click on Button -> you can see the data value from Kepware in the label 

![image](https://user-images.githubusercontent.com/101785012/161979209-ea02b0f4-3c8e-4796-8107-c3e4b98e8d3d.png)

#  Read running Data from Kepware (using Timer) [Heartbeat simulation]

1. Create a new form with LiveDataControl, Timer and a label 

![image](https://user-images.githubusercontent.com/101785012/161981426-faeac3ba-0a0d-44c7-951c-dca00845eae0.png)

2. Go to Form/scripts - Select initForm, and add "setProperty("CURRENT_VALUE", 0)"
3. Write a function to read data from Kepware 
4. On Timer properties check enabled and set the interval value 

![image](https://user-images.githubusercontent.com/101785012/161983684-928ea170-3335-41c9-bf3c-2b26111610b1.png)


### Read function (form)
```
  function readTagValuesFromGroup(liveDataControl, varGroupName) {
        catch (Exception, function(e) {
            handleException(e, "functions", "readTagValuesFromGroup(" + liveDataControl + "," + varGroupName + ")")
        })
        group = null
        servers = liveDataControl.getServers()
        serverCount = servers.length
        for (i = 0; i < serverCount; i++) {
            group = servers[i].getGroup(varGroupName)
            println(servers[i])
            if (group != null)
                break
        }

        if (group == null) {
            return null
        }

        items = group.getItems()
        itemArray = items.getItems()
        LiveDataSource = class com.rockwell.livedata.LiveDataSource
        itemData = group.syncRead(LiveDataSource::OPCDevice, itemArray)
        return itemData
    }

```
### Timer - fired 
```
itemData = readTagValuesFromGroup(liveDataControl1, "ReadGroup01")
if (itemData != null) {
    value = itemData[0].getValue()
    currentValue = getProperty("CURRENT_VALUE")
    if (value.toString().equals(currentValue)) {
        timer1.stop()
        dialogError("PLC Down")
    } else if (value >50){
        setProperty("CURRENT_VALUE", value)
        //timer1.stop()
       // dialogError("Rotation Count is 50")
        lbHeartbeat.setText(createTime() +" WARNING : Live Data RotationCount value is " +value.toString())
        }
    else {
        setProperty("CURRENT_VALUE", value)
        lbHeartbeat.setText(createTime()+" INFO : Live Data RotationCount value is " +value.toString())
    }

}
```
4. Run the code and see the changes (Gets triggered every 5 seconds and updates the current value on the screen)

![image](https://user-images.githubusercontent.com/101785012/161983881-84ef5296-71ec-4976-b604-9c9b6b26dc64.png)

![image](https://user-images.githubusercontent.com/101785012/161983293-2cadd342-0abd-444d-b8fa-ac26c6c8152e.png)

## Accessing data via Event Service  
1. Open the New Event sheet and add the Live Data event 
![image](https://user-images.githubusercontent.com/101785012/162964615-2afe447d-a219-4719-83ad-084d2777ff04.png)

![image](https://user-images.githubusercontent.com/101785012/162965304-17ff4591-8c5f-4cf7-9843-a52229cda6eb.png)

2. Add functions in EventSheetDefinitions 
![image](https://user-images.githubusercontent.com/101785012/162976443-d15eed78-9edc-4610-9a7f-884972d8bd48.png)

3. Use Live Data event to call a function written in the Event service 

![image](https://user-images.githubusercontent.com/101785012/162976161-c7b26d0a-9674-4c59-bf7f-d1f835698343.png)


### Read data from the Live data Event

1. Add read data to the Live Data Event 
2. Use the below code snippet 

```
function processDataChange(GroupDataEvent, esLiveData1) {

      items = GroupDataEvent.getItems()
      foreach liveDataItem(items) {
          liveDataItems = liveDataItem.getParent()
          liveDataGroup = liveDataItems.getParent()
          groupName = liveDataGroup.getName()
          println(liveDataGroup)
          data = GroupDataEvent.getData(GroupDataEvent.getItems()[0].getValue() println(data)

          }

      }
```

### Write data to the Live data Event

1. Add write data to the Live Data Event 
2. Use the below code snippet 

```
function writeValueToLiveData(varLiveDataControl, varGroup, arrayTags, arrayValue) {
          catch (Exception, function(e) {
              println(e)
          })

          servers = varLiveDataControl.getServers()
          lvdGroup = servers[0].getGroup(varGroup)
          lvdItems = lvdGroup.getItems()
          lvItems = lvdItems.getItems()

          itemsToWrite = createArray(arrayTags.length)
          for (i = 0; i < arrayTags.length; i++) {
              foreach lvItem(lvItems) {
                  if (lvItem.getName().equals(arrayTags[i])) {
                      itemsToWrite[i] = lvItem
                      break
                  }
              }
          }

          lvdGroup.asyncWrite(itemsToWrite, arrayValue)
      }
```

### Monitor changes in Live Data/ Read data and write them in Live Data 
1. Add two read groups, one for Monitor and another for reading 
![image](https://user-images.githubusercontent.com/101785012/162976822-cebc5dd4-c407-4519-aa50-3ca1c59213c7.png)
2. Use the below functions in Eventsheetdefnitions 

Simple Flow chart for better understanding 

![image](https://user-images.githubusercontent.com/101785012/162982459-9b4d7423-245c-4a18-9e4a-f19e5d5e7391.png)

```
function readTagValuesFromGroup(GroupDataEvent, esLiveData1) {
    items = GroupDataEvent.getItems()
    data = null
    foreach liveDataItem(items) {
        liveDataItems = liveDataItem.getParent()
        liveDataGroup = liveDataItems.getParent()
        groupName = liveDataGroup.getName()
        if (groupName.equals("Read")) {
            data = GroupDataEvent.getData(GroupDataEvent.getItems()[0]).getValue()
            if (data != null) {
                itemData = readLiveDataValue(esLiveData1, "ReadTemp")
                println(itemData[0].getValue().toString())
                if (itemData[0].getValue().toString() != null) {
                    arrayTags = createArray(1)
                    arrayValue = createArray(1)
                    arrayTags[0] = "Channel2.Device1.Global.Test_3.DATA"
                    arrayValue[0] = itemData[0].getValue().toString()
                    writeValueToLiveData(esLiveData1, "Write", arrayTags, arrayValue)
                }
            }
        }
    }

}

function readLiveDataValue(varLiveDataControl, varGroup) {
    catch (Exception, function(e) {
        println(e)
    })
    servers = varLiveDataControl.getServers()
    group = servers[0].getGroup(varGroup)
    items = group.getItems()
    itemArray = items.getItems()
    itemsToRead = createArray(itemArray.length)
    for (i = 0; i < itemArray.length; i++) {
        foreach item(itemArray) {
            tag = item.toString()
            if (tag.contains("RandomValueMax")) {
                itemsToRead[i] = item
                i++
            }
        }
        break
    }
    LiveDataSource = class com.rockwell.livedata.LiveDataSource
    itemData = group.syncRead(LiveDataSource::OPCDevice, itemsToRead)
    return itemData
}

function writeValueToLiveData(varLiveDataControl, varGroup, arrayTags, arrayValue) {
    catch (Exception, function(e) {
        println(e)
    })

    servers = varLiveDataControl.getServers()
    lvdGroup = servers[0].getGroup(varGroup)
    lvdItems = lvdGroup.getItems()
    lvItems = lvdItems.getItems()

    itemsToWrite = createArray(arrayTags.length)
    for (i = 0; i < arrayTags.length; i++) {
        foreach lvItem(lvItems) {
            if (lvItem.getName().equals(arrayTags[i])) {
                itemsToWrite[i] = lvItem
                break
            }
        }
    }
    lvdGroup.asyncWrite(itemsToWrite, arrayValue)
}
```
3. Call the function from Live Data -> data change event _"readTagValuesFromGroup(GroupDataEvent, esLiveData1)"_




