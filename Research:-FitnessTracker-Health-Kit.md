# Welcome to the S4-FitnessTracker-HealthKit wiki!

## Why am I working on this project?
For more school education I choose as specialisation the "Smart mobile" route. We need to make this semester one individual project per 4 weeks so one Android, one IOS and one PWA / hybrid app. To determine a project case when spun a wheel with numbers on it and the number was a project we needed to make.

## What is the project I will be working on in this repo?
I'am going to create a IOS app that keeps track of the following:
* Step counter: total steps the user has made since the last reboot of the device
* Total steps taken this morning
* Total steps taken this whole day

When I completed this app I will try to incorporate more fitness functionality's to make a more complete app.

## Where do I start?
First i'm going to do some searching on the internet for what I might use to count steps on an IOS device combined with the steps from an Apple watch. After that I will write a research on how to use this for my case so the question will be: "How can I use XX to count steps on an IOS device and Apple watch". Then I will determine the criteria like IOS version etc. and write the rest of the research.

## What will I use to count steps using Iphone and Apple watch?
After I did some researching I found out that a way to track the fitness data across devices that get synced via you Apple account. So I will be trying to use this framework.

### Source(s):
* https://developer.apple.com/documentation/healthkit

# Research

## What is Health Kit
HealthKit provides a central repository for health and fitness data on iPhone and Apple Watch. With the user’s permission, apps communicate with the HealthKit store to access and share this data. You can use HealthKit to track heart rate, steps and more.

### Source(s):
* https://developer.apple.com/documentation/healthkit
* https://www.iculture.nl/uitleg/healthkit/

## How can I use HealthKit to count steps on an IOS device
First of all we will need to specify the access we want to get from the user in the info of the project. We will need the following permissions: "Privacy - Health Share Usage Description" and "Privacy - Health Update Usage Description". And be sure to make a descriptive message to let the user know why you need this data.

After this we will create a new file where we will query the data from Health Kit. I called the file "HealthStore". In this file we need to import HealthKit:

```swift
import HealthKit
```

After create the class:
```swift
class HealthStore {

}
```

After we imported it we can start and use it in the class. First we will make a couple of variable to store data we need to get data.

```swift
    var healtStore: HKHealthStore?
    var query: HKStatisticsCollectionQuery?
```

After this we actually have to initialize the healthStore variable. We do this in the init function:

```swift
    init() {
        if HKHealthStore.isHealthDataAvailable() {
            healtStore = HKHealthStore()
        }
    }
```

Now we make a function that requests the permissions. The stepType variable specifies what the permission are we want to use after this we check if the healtstore is correct and then we ask for the permission. If accepted it will complete.

```swift
func requestAuthorization(completion: @escaping (Bool) -> Void) {
        let stepType = HKQuantityType.quantityType(forIdentifier: HKQuantityTypeIdentifier.stepCount)!
        
        guard let healtStore = self.healtStore else {return completion(false)}
        
        healtStore.requestAuthorization(toShare: [], read: [stepType]) { success, error in
            completion(success)
        }
    }
```

The last thing we need to do in this class is the actual getting the data from the health store. We will create a function called: "calculateSteps"

```swift
func calculateSteps(completion: @escaping (HKStatisticsCollection?) -> Void) {
        let stepType = HKQuantityType.quantityType(forIdentifier: HKQuantityTypeIdentifier.stepCount)!
        
        let startDate = Calendar.current.date(byAdding: .day, value: -7, to: Date())
        
        let anchorDate = Calendar(identifier: .iso8601).date(from: Calendar(identifier: .iso8601).dateComponents([.yearForWeekOfYear, .weekOfYear], from: Date()))!
        
        let daily = DateComponents(day: 1)
        
        let predicate = HKQuery.predicateForSamples(withStart: startDate, end: Date(), options: .strictStartDate)
        
        query = HKStatisticsCollectionQuery(quantityType: stepType, quantitySamplePredicate: predicate, options: .cumulativeSum, anchorDate: anchorDate, intervalComponents: daily)
        
        query!.initialResultsHandler = { query, statisticsColletion, error in
            completion(statisticsColletion)
        }
        
        if let healtStore = healtStore, let query = self.query {
            healtStore.execute(query)
        }
}
```

This function will get the steps data from the health store of the past seven days. In the line the starts with "query =" you see that as an option .cumulativeSum is specified this means that the steps from the watch and the phone get added to each other so you can have your phone off and it will still count the step the watch makes.

Now that that file is done we will go to the ContentView and display the data from the health store in the requirements we use.

First we need some variables to store the health store and to store the steps to display.

```swift
    private var healtStore: HealthStore?
    @State private var stepsLastSevenDays: Double = 0;
    @State private var stepsThisMorning: Double = 0;
    @State private var stepsFromBoot: Double = 0;
    @State private var stepsThisDay: Double = 0;
```

After this we will init the health store.

```swift
    init() {
        healtStore = HealthStore()
    }
```

After this we will create a function to check if the permission already is allowed or show the screen. If the permission is already accepted then we can query the data from the past seven days and get steps from them.

```swift
private func initHealthKit() {
        if let healtStore = healtStore {
            healtStore.requestAuthorization { success in
                if success {
                    healtStore.calculateSteps { statisticsColletion in
                        if let statisticsColletion = statisticsColletion {
                            getStepsFromLastSevenDays(statisticsColletion)
                            getStepsFromThisMorning(statisticsColletion)
                            getStepsFromThisDay(statisticsColletion)
                            getStepsFromDeviceBoot(statisticsColletion)
                        }
                    }
                }
            }
        }
    }
```

We will call this function in the .onAppear of the VStack so it fires when the app loads.

The next function I will only display one because they are the some only other dates. This wil count the steps and put them into the @State variable:

```swift
private func getStepsFromThisDay(_ statisticsColletion: HKStatisticsCollection) {
        // Get the start of today in the user's local time zone
        guard let startDate = Calendar.current.date(bySettingHour: 0, minute: 0, second: 0, of: Date()) else { return }

        // Get the date with time set to 23:59:59 in the user's local time zone
        guard let endDate = Calendar.current.date(bySettingHour: 23, minute: 59, second: 59, of: startDate) else { return }
        
        stepsThisDay = 0;
        
        statisticsColletion.enumerateStatistics(from: startDate, to: endDate) { statistics, stop in
            let count = statistics.sumQuantity()?.doubleValue(for: .count())
            
            guard let count = count else { return }
            stepsThisDay += count
        }
    }
```

Then we can display these variable in the UI with: 

```swift
Text("\(stepsThisMorning, specifier: "%.0f")").padding()
```
## Criteria
* Needs to support latest version of IOS (16)
* Needs to be able to count steps in background

## Result
After creating some function that query the pedometer data from different times, I added the data to a simple list view to make it a little bit nicer. The result of this is as following.

<img src="https://user-images.githubusercontent.com/43666923/225860297-fca00034-e50d-47b0-8ec7-1b0f0683ed9d.jpeg" width="200" height="400">

In this result I also made it so that the list is refreshable so you can drag from the top to get new data from the pedometer.

## Conclusion
In conclusion, I set out to develop an iOS app that tracks the step count of a user with the combined steps from the iPhone and the Apple watch. I found that the HealthKit framework from Apple provides access to the things we need, so it can be used to count steps. I provided a detailed guide on how to use Health Kit to count steps. Ultimately, I was able to create an app that displays step count data in a list view.

## Advice
HealthKit is nice to use when you want to count steps using the apple watch and the iPhone combined. When you do not want to count the steps from the apple watch I recommend just using Core Motion as it is more easy to understand that HealthKit. When you want to have a fully functional fitness app I recommend to use Health Kit as it is easier to implement more then just the step count.

