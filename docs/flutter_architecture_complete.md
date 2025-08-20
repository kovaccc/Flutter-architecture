# Central Architecture Repository

## Reference the **[flutter_architecture](https://bitbucket.org/sbetroisdorf/flutter_architecture/src/master/packages/flutter_architecture/)** package

## Setup mason and the architecture brick

Install `mason_cli` from pub.dev

```dart
dart pub global activate mason_cli
```

Once **mason_cli** is installed, we can use the init command to initialize mason in the current directory. This will generate a mason.yaml and allow mason to work with bricks scoped locally within the workspace.

```dart
mason init
```

Now that we have a mason.yaml, we can uncomment the "feature_scaffold" brick

```yaml
bricks:
  feature_scaffold:
    git:
      url: https://github.com/DMesek/feature_scaffold.git
```

Then, we can use the get command to install all bricks defined in the nearest parent mason.yaml.

```dart
mason get
```

## Installing Flutter Architecture extension

**Step 1:** Download the **vsix** file from [here](https://4ofthem-my.sharepoint.com/personal/dmesek_4ofthem_eu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fdmesek%5F4ofthem%5Feu%2FDocuments%2FVSCode%20Extensions&ga=1).

**Step 2:** Install the **vsix** extension to vscode:

<img src="../flutter_handbook/assets/install_guide.png"/>

**Step 3:** Open the command pallete (cmd+shift+p) and type **Flutter Architect**.

# Central Architecture Repository

## Reference the **[flutter_architecture](https://bitbucket.org/sbetroisdorf/flutter_architecture/src/master/packages/flutter_architecture/)** package


## Setup mason and the architecture brick

Install `mason_cli` from pub.dev

```dart
dart pub global activate mason_cli
```

Once **mason_cli** is installed, we can use the init command to initialize mason in the current directory. This will generate a mason.yaml and allow mason to work with bricks scoped locally within the workspace.

```dart
mason init
```

Now that we have a mason.yaml, we can uncomment the "feature_scaffold" brick


Then, we can use the get command to install all bricks defined in the nearest parent mason.yaml.

```dart
mason get
```

## Installing Flutter Architecture extension

**Step 1:** Download the **vsix** file from [here](https://4ofthem-my.sharepoint.com/personal/dmesek_4ofthem_eu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fdmesek%5F4ofthem%5Feu%2FDocuments%2FVSCode%20Extensions&ga=1).

**Step 2:** Install the **vsix** extension to vscode:

<img src="../example/flutter_handbook/assets/install_guide.png"/>

**Step 3:** Open the command pallete (cmd+shift+p) and type **Flutter Architect**.


  <img src="../flutter_handbook/assets/flutter_4ot.png" />
  
# 📚 Four of Them Flutter Handbook

## Introduction
This handbook is an essential resource to build great mobile applications, and its goal is to:

  *  🎯 Provide a clear understanding of Flutter’s capabilities and best practices.

  *  🚀 Guide you through the development of mobile applications using Flutter in a way that is both efficient and effective.
  
  *  ✨ Promote clean, maintainable, and reusable code practices.

You can:

  * 📖 Read Chapter by Chapter: For a step-by-step learning experience and to gain a thorough understanding.

  * 🔍 Navigate Directly to Specific Topics: Jump straight to what you're interested in.


For best reading experience clone the repository and some markdown preview extension.

## Chapters
* 📘 **Basics**
    * [Dependencies](basics/dependencies.md)
    * [Linter](basics/linter.md)
    * [Statics](basics/statics.md)
    * [Dos and don'ts](basics/dos_and_donts.md)
* 🏗️ **Architecture**
    * [Overview](architecture/architecture_overview.md)
    * [Reusable stuff](architecture/reusable_stuff.md)
* 🚫 **Error Handling**
    * [EitherType](error_handling/either_type.md)
    * [Failure](error_handling/failure.md)
    * [Global Error Handling](error_handling/global_error_handling.md)
* 📝 **Forms**
    * [FormBuilder](forms/form_builder.md)
* 🧪 **Testing**
    * [Introduction to Testing](testing/introduction_to_testing.md)
    * [Unit Tests](testing/unit_tests.md)
* 🧱 **Mason**
    * [Bricks](mason/bricks.md)
    * [Add Feature](mason/add_feature.md)
* 💡 **Tips and Tricks**
    * [Snippets](tips_and_tricks/flutter_snippets.md)
    * [Extensions](tips_and_tricks/extensions.md)



# 📐✏️ Architecture overview

- **[Architecture Diagram](#📊-architecture-diagram)**
- **[Folder structure](#🗂️-folder-structure)**
- **[Layers]()**
    - **[Major layers](#major-layers)**
      - **[Data layer](#📂-1-data-layer)**
          - **[Data Sources](#data-sources)**
            - **[Local Data Source](#local-data-sources)**
            - **[Remote Data Source](#remote-data-sources)**
          - **[Mappers](#mappers)**
          - **[Models](#models)**
          - **[Repository Implementations](#repository-implementations)**
          - **[Service Implementations](#service-implementations)**
      - **[Domain layer](#🧠-2-domain-layer)**
          - **[Entities](#entities)**
          - **[Repositories](#repository-implementors)**
          - **[Services](#repository-implementors)**
          - **[Use Cases](#useCases)**
      - **[Presentation layer](#🎨-3-presentation-layer)**
          - **[Notifiers](#notifiers)**
          - **[Pages](#pages)**
          - **[Widgets](#widgets)**
    - **[Accessory layers](#accessory-layers)**
      - **[Core layer](#⚙️-4-core-layer)**
      - **[Dependency injection layer](#💉-5-dependency-injection-layer)**


# 📊 Architecture Diagram

<img src="../flutter_handbook/assets/architecture_diagram.png"/>

# 🗂️ Folder Structure 

<img src="../flutter_handbook/assets/folder_structure.png">



# 🏗️ 3+2 Layered Architecture

## 📖 Overview
The "3+2 Layered Architecture" that we are using is optimizing flexibility, testability, and adaptability. Based on Clean Architecture and Separation of Concerns, it consists of three major layers and two accessory layers, each with specific roles.

## 📚 Detailed Structure

### Major Layers

### 📂 1. Data Layer
- **Purpose:** Manages data persistence and database interactions.
- **Functionality:** Encapsulates data operations for a modular and testable design.
- **Flexibility:** Supports various database implementations.
- **Components:** 
    - **Data Sources**
    - **Data Models**
    - **Mappers**
    - **Repository Implementations**
    - **Service Implementations**

#### Data Sources
Data Sources are the components responsible for handling raw data input and output. They directly interact with external data systems, like databases or network APIs, abstracting the details of data retrieval and storage from the rest of the application.

##### Local Data Sources
Local data sources handles data interactions within the device's storage. 

##### Remote Data Sources
Remote data source handles data exchange with external systems over the network, such as APIs or cloud databases.


#### Models
Models are objects that represent some remote resources. We can create Response and Request models depending on our usecase. These objects implement some serialization/deserialization logic, mostly fromJson (for Response models) and toJson (for Request models).

```dart
part 'weather_response.g.dart';

@JsonSerializable(fieldRename: FieldRename.snake)
class WeatherResponse {
  @JsonKey(name: 'main')
  final TemperatureInfoResponse temperatureInfo;

  WeatherResponse(this.temperatureInfo);

  factory WeatherResponse.fromJson(Map<String, dynamic> json) =>
      _$WeatherFromJson(json);
}

@JsonSerializable(fieldRename: FieldRename.snake)
class TemperatureInfoResponse {
  final double temp;
  final int pressure;
  final int humidity;

  TemperatureInfoResponse(
    this.temp,
    this.pressure,
    this.humidity,
  );

  factory TemperatureInfoResponse.fromJson(Map<String, dynamic> json) =>
      _$TemperatureInfoFromJson(json);
}
```
#### Mappers
Entity mappers are simply functions that convert some Response into a corresponding entity, or some Entity to a corresponding Request. They are injected into the constructor of a repository in order to improve testability and flexibility.

```dart
typedef EntityMapper<Entity, Model> = ({
  Entity Function(Model) responseMapper,
  Model Function(Entity)? requestMapper,
});

```
You can create a simple Provider that provides the EntityMapper function:

```dart
final weatherEntityMapperProvider =
    Provider<EntityMapper<Weather, WeatherResponse>>(
  (ref) => (
    responseMapper: (response) => Weather(
          humidity: response.temperatureInfo.humidity,
          pressure: response.temperatureInfo.pressure,
          temp: response.temperatureInfo.temp,
        ),
    requestMapper: null,
  ),
);
```
The advantage of providing mapper function using **Providers** is the ease of accessing other entity mappers using ref. This makes testing super easy and is with the *Single Responsibility Principle*:

#### Repository Implementations
Repository implementations act as a concrete implementations for the repository interfaces defined in the Domain layer. This allows the rest of the application to remain agnostic of the specific details of how the data is being retrieved and stored. The return type of all methods inside of a repository implentations should be **[EitherFailureOr\<T>](../error_handling/either_type.md)**.

```dart
class WeatherRepositoryImpl
    with ErrorToFailureMixin
    implements WeatherRepository {
  final WeatherRemoteDataSource _weatherClient;
  final EntityMapper<Weather, WeatherResponse> _weatherMapper;

  WeatherRepositoryImpl(
    this._weatherClient,
    this._weatherMapper,
  );

  EitherFailureOr<Weather> getWeatherFor({
    required double longitude,
    required double latitude,
  }) =>
      execute(
        () async {
          final response = await _weatherClient.getWeatherFor(
            latitude: latitude,
            longitude: longitude,
          );
          final weather = _weatherMapper.responseMapper(response);
          return Right(weather);
        },
        errorResolver: BasicErrorResolver(),
      );
}

```

#### Service Implementations
Service implementations act as a concrete implementations for the service interfaces defined in the Domain Layer, handling the specifics of external communications and data processing while abstracting these details from the core business logic.
The return type of all methods inside of a service implentations should be **[EitherFailureOr\<T>](../error_handling/either_type.md)**.

```dart
class LocationServiceImpl implements LocationService {
  final EntityMapper<Location, Position> _locationMapper;
  final GelocatorWrapper _geolocator;
  LocationServiceImpl(
    this._locationMapper,
    this._geolocator,
  );

  EitherFailureOr<Location> getLocation() async {
    try {
      final position = await _geolocator.currentPosition;
      return Right(_locationMapper.responseMapper(position));
    } on TimeoutException {
      return Left(LocationFailure());
    }
  }
}
```

### 🧠 2. Domain Layer
- **Purpose:** Central to the application, focusing on business logic.
- **Characteristics:** 
    - **Independence:** Free from UI or external influences.
    - **Low Coupling:** Uses Dependency Inversion for enhanced testability.
- **Components:** 
    - **Entities** 
    - **Use Cases** 
    - **Repositories** 
    - **Services** 

### Entities
Entities are objects that represent a real-world objects or concepts with their properties and behaviors. 
Each entity should extend **Equatable** to support value equality.

```dart
import 'package:equatable/equatable.dart';

class Weather extends Equatable {
  final double temp;
  final int pressure;
  final int humidity;

  const Weather({
    required this.temp,
    required this.pressure,
    required this.humidity,
  });

  @override
  List<Object?> get props => [temp, pressure, humidity];

  @override
  String toString() => 'Weather($temp, $pressure, $humidity)';
}

```

### Repositories
Abstract interfaces that define how data should be accessed and manipulated by the business logic ensuring the Domain layer remains independent from the actual implementation of these repositories in the data layer.

```dart
abstract interface class WeatherRepository {
  EitherFailureOr<Weather> getWeatherFor({
    required double longitude,
    required double latitude,
  });
}
```

### Services
Abstract interfaces that defiine operations and functionalities provided by external sources, ensuring the Domain layer remains independent from the actual implementation of these services in the data layer.

```dart
abstract interface class LocationService {
  EitherFailureOr<Location> getLocation();
}
```

### Use Cases
Use Cases encapsulate the logic required for particular business processes or scenarios .They are independent of external elements like databases and user interfaces, focusing solely on executing the steps necessary to fulfill a specific business operation or workflow. This separation ensures that the business rules are isolated from external influences, making the system more adaptable and easier to test and maintain.

```dart
class GetLocalWeatherUseCase {
  final WeatherRepository _weatherRepository;
  final LocationService _locationService;
  final PermisisonService _permisisonService;

  GetLocalWeatherUseCase(
    this._weatherRepository,
    this._locationService,
    this._permisisonService,
  );

  EitherFailureOr<Weather> call() async {
    final hasPermission = await _permisisonService.checkLocationPermission();
    if (hasPermission.isLeft) return Left(hasPermission.left);

    final location = _locationService.getLocation();
    return location.fold(
      (failure) => Left(failure),
      _getWeatherForLocation,
    );
  }

  EitherFailureOr<Weather> _getWeatherForLocation(Location location) =>
      _weatherRepository.getWeatherFor(
        longitude: location.longitude,
        latitude: location.latitude,
      );
}
```

### 🎨 3. Presentation Layer
- **Purpose:** Manages user interaction and UI.
- **Features:** 
    - **UI Independence:** Supports various platforms.
- **Components:** 
    - **Pages** 
    - **Notifiers** 
    - **Widgets** 

### Notifiers
StateNotifiers have the responsibility to trigger certain use cases based on some user input, then update the state of the UI accordingly. You can reduce a lot of boilerplate code by using the **[BaseStateNotifier](reusable_stuff.md#basestatenotifier)**, if the BaseState object adequately represents your widget's state.

```dart
class WeatherNotifier extends BaseStateNotifier<Weather> {
  final GetLocalWeatherUseCase _getLocalWeather;

  WeatherNotifier(
    this._getLocalWeather,
    super.ref,
  );

  void getLocalWeather() => execute(_getLocalWeather());
}
```

If the BaseState does not cover all your possible widget states, simply extend **[SimpleStateNotifier](reusable_stuff.md#simplestatenotifier)** or the default **StateNotifier** class:

```dart
final exampleSimpleStateNotifierProvider =
StateNotifierProvider<ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) {
    return ExampleSimpleStateNotifier(
      ref.watch(exampleRepositoryProvider),
      ref,
    )..getData();
  },
);

class ExampleSimpleStateNotifier extends SimpleStateNotifier<ExampleSimpleState> {
  final ExampleRepository _exampleRepository;

  ExampleSimpleStateNotifier(this._exampleRepository, Ref ref)
      : super(ref, const ExampleSimpleState.initial());

  Future<void> getData() async {
    state = const ExampleSimpleState.fetching();
    final response = await _exampleRepository.getData();
    response.fold(
          (failure) => state = ExampleSimpleState.error(failure),
          (result) => state = ExampleSimpleState.success(result),
    );
  }
}
```

```dart
part 'example_simple_state.freezed.dart';

@freezed
class ExampleSimpleState with _$ExampleSimpleState {
  const factory ExampleSimpleState.initial() = _Initial;

  const factory ExampleSimpleState.empty() = _Empty;

  const factory ExampleSimpleState.fetching() = _Fetching;

  const factory ExampleSimpleState.success(String sentence) = _Success;

  const factory ExampleSimpleState.error(Failure failure) = _Error;
}
```

### Pages
Pages are specialized widgets that serve as individual screens or views in an application, each encompassing a full user interface for a specific feature or functionality.

### Widgets
Widgets are reusable building blocks that can be used to create the user interface.

```dart
class WeatherPage extends ConsumerWidget {
  const WeatherPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(weatherNotifierProvider);
    return Scaffold(
      body: Center(
        child: switch (state) {
          BaseInitial<Weather>() => Text('Initial'),
          BaseLoading() => CircularProgressIndicator(),
          BaseData(data: final weather) => Text(weather.toString()),
          BaseError(failure: final failure) => Text(failure.title),
        },
      ),
    );
  }
}
```

### Accessory Layers

### ⚙️ 4. Core Layer
- **Purpose:** Provides shared resources and utilities.
- **Contents:** Common interfaces, utility functions, and shared resources.
- **Role:** Centralizes code for reusability and consistency.

### 💉 5. Dependency Injection Layer
- **Purpose:** Manages and configures dependencies.
- **Implementation:** Configuration files or code setups.
- **Visibility Control:** Ensures proper exposure of APIs and implementations.

DI with Riverpod's provider offers a more flexible and powerful API for managing dependencies, allowing us to access them from anywhere in our code. This approach enhances the flexibility and scalability of dependency management in application.

```dart
// ********* DATA LAYER *********
final _weatherRepositoryProvider =
    Provider<WeatherRepository>((ref) => WeatherRepositoryImpl(
          ref.watch(apiClientProvider),
          ref.watch(weatherEntityMapperProvider),
        ));

final _locationServiceProvider = Provider<LocationService>(
  (ref) => LocationServiceImpl(
    ref.watch(locationEntityMapperProvider),
    ref.watch(geolocatorWrapperProvider),
  ),
);

// ******** DOMAIN LAYER ********
final _weatherUseCaseProvider = Provider<GetLocalWeatherUseCase>(
  (ref) => GetLocalWeatherUseCase(
    ref.watch(_weatherRepositoryProvider),
    ref.watch(_locationServiceProvider),
    ref.watch(permissionServiceProvider),
  ),
);

// ***** PRESENTATION LAYER ******
final weatherNotifierProvider =
    BaseStateNotifierProvider<WeatherNotifier, Weather>(
  (ref) => WeatherNotifier(
    ref.watch(_weatherUseCaseProvider),
    ref,
  )..getLocalWeather(),
);
```

## 🎯 Conclusion
The 3+2 Layered Architecture in Flutter provides a structured, scalable approach for building applications. It ensures separation of concerns across layers, resulting in a maintainable, testable, and adaptable codebase.
**


# 🔁 Reusable Stuff

### Example (BaseStateNotifier)

```dart
final exampleNotifierProvider = BaseStateNotifierProvider<ExampleStateNotifier, String>(
      (ref) => ExampleStateNotifier(ref.watch(exampleRepositoryProvider), ref),
);

class ExampleStateNotifier extends BaseStateNotifier<String> {
  final ExampleRepository _exampleRepository;

  ExampleStateNotifier(this._exampleRepository, super.ref);

  Future getSomeStringFullExample() =>
      execute(
        //Function that is called. Needs to have the same success return type as State
        _exampleRepository.getSomeString(),

        //Set to true if you want to handle error globally (ex. Show error dialog above the entire app)
        globalFailure: true,

        //Set to true if you want to show BaseLoadingIndicator above the entire app
        globalLoading: false,

        //Set to true if you want to update state to BaseState.loading()
        withLoadingState: true,

        //Set to true if your method gets called more than once in a short period,
        //with debounceDuration param, default Duration can be changed
        withDebounce: false,

        //Do some actions with data
        //If you return true, base state will be updated to BaseState.data(data)
        //If you return false, state will not be updated
        onDataReceived: (data) {
          // Custom handle data
          return true;
        },

        //Do some actions with failure
        //If you return true, base state will be updated to BaseState.error(failure)
        //If you return false, state will not be updated
        onFailureOccurred: (failure) {
          // Custom handle data
          return true;
        },
      );

  //Example of the API request with global loading indicator
  Future getSomeStringGlobalLoading() =>
      execute(
        _exampleRepository.getSomeString(),
        globalLoading: true,
        withLoadingState: false,
      );
}
```

### Example (SimpleStateNotifier)

If BaseStateNotifier restrain you in some way and its BaseState does not cover your use case, but
you want to use some benefits of BaseNotifier, then SimpleStateNotifier is here for you

```dart
final exampleSimpleStateNotifierProvider = StateNotifierProvider<
    ExampleSimpleStateNotifier,
    ExampleSimpleState>(
      (ref) {
    return ExampleSimpleStateNotifier(
      ref.watch(exampleRepositoryProvider),
      ref,
    );
  },
);

class ExampleSimpleStateNotifier extends SimpleStateNotifier<ExampleSimpleState> {
  final ExampleRepository _exampleRepository;

  ExampleSimpleStateNotifier(this._exampleRepository, Ref ref)
      : super(ref, const ExampleSimpleState.initial());

  /// Example method when you want to get state updates when calling some repository method
  Future<void> getSomeStringSimpleExample() async {
    await debounce();
    state = const ExampleSimpleState.fetching();
    final response = await _exampleRepository.getSomeOtherString();
    response.fold(
          (failure) {
        state = ExampleSimpleState.error(failure);
      },
          (data) {
        if (data.isEmpty) {
          state = const ExampleSimpleState.empty();
        } else {
          state = ExampleSimpleState.success(data);
        }
      },
    );
  }

  /// Example method when you want to use global loading and global failure methods 
  /// when calling some repository method
  Future<void> getSomeStringSimpleExampleGlobalLoading() async {
    showGlobalLoading();
    final response = await _exampleRepository.getSomeOtherString();
    response.fold(
          (failure) {
        setGlobalFailure(failure);
      },
          (data) {
        clearGlobalLoading();
        if (r.isEmpty) {
          state = const ExampleSimpleState.empty();
        } else {
          state = ExampleSimpleState.success(data);
        }
      },
    );
  }
}
```

## BaseState<State>

It contains of the most commonly used states:

1. **initial**

2. **loading**

3. **data(State)** - ex. Used for showing successful API call response

4. **error(Failure)**

**State** has to be the same type as the return value from the function that is called

```dart
@freezed
class BaseState<State> with _$BaseState<State> {
  const factory BaseState.initial() = _Initial;

  const factory BaseState.loading() = _Loading;

  const factory BaseState.data(State data) = _Data;

  const factory BaseState.error(Failure failure) = _Error;
}
```

## SimpleStateNotifier

Abstract StateNotifier class which provides some convenient methods to be used by subclassing it. It
can be used when BaseState doesn't suit you and you need more states. Convenient methods it provides are:
* **showGlobalLoading** & **clearGlobalLoading** for handling global loading

* **setGlobalFailure** for handling global failure (will automatically call **clearGlobalLoading**
  before showing global failure)

* **on** for subscribing to another notifier's state changes so you can react appropriately

* **debounce** for waiting multiple method calls before only one method call can be executed

## BaseStateNotifier

Abstract StateNotifier class which extends SimpleStateNotifier and uses BaseState class as its state. It provides all convenient 
methods like SimpleStateNotifier (**showGlobalLoading**, **clearGlobalLoading**, **setGlobalFailure** and **on**) through inheritance 
and additionally execute method which will be explained in the next paragraph.

### Execute method

The main **BaseStateNotifier** method which supports different options for handling the data,
failures and loading.

```dart
  @protected
Future execute(EitherFailureOr<DataState> function, {
  PreHandleData<DataState>? onDataReceived,
  PreHandleFailure? onFailureOccurred,
  bool withLoadingState = true,
  bool globalLoading = false,
  bool globalFailure = true,
  bool withDebounce = false,
  Duration debounceDuration = const Duration(milliseconds: 500),
});
```

* **function** parameter receives method to execute with return value **[EitherFailureOr\<DataState>](../error_handling/either_type.md)**.

* **withLoadingState** bool parameter says while calling and waiting **function** to finish, loading
  state should be set.

* **globalLoading** bool parameter says while calling and waiting **function**
  to finish, loading over the the whole app should be shown.

* **globalFailure** bool parameter says if **function** returns Failure, should it be shown globally
  over the whole app or not. &nbsp;

If your method gets called more than once in a short period, you can set **withDebounce** param to true to wait for
**debounceDuration**, if **debounceDuration** is not provided, default will be used.

To filter and control which data will update the state, **onDataReceived** callback can be passed.
Alternatively, if callback always return false, custom data handling can be implemented. &nbsp;

To filter and control which failure will update the state or be shown globally, **onFailureOccurred**
callback can be passed. Similar to **onDataReceived** if always returned false, custom failure
handling can be implemented.

## Global loading

**globalLoadingProvider** can be used to show the loading indicator without updating
**BaseStateNotifier** state.

```dart

final globalLoadingProvider = StateProvider<bool>((_) => false);
```

### Loading example

**BaseLoadingIndicator** can be shown by setting **globalLoading** inside of execute method to
**true**

```dart
//...
Future getSomeString() =>
    execute(
      _exampleRepository.getSomeString(),
      globalLoading: true,
    );
//...
```

You can also change **BaseNotifier** state to BaseState.loading by setting
**withLoadingState** to **true**

```dart
//...
Future getSomeString() =>
    execute(
      _exampleRepository.getSomeString(),
      globalLoading: true,
      withLoadingState: true,
    );
//...
```

## Global failure

Global failure is explained in details in error handling chapter

### Failure example

**globalFailureProvider** listener will be triggered by setting **globalFailure** inside of execute
method to **true** when failure happens. If set to false, instead of updating globalFailureProvider,
**BaseStateNotifier** state will be set to error so the failure can be shown directly on the screen,
not in the overlay as a toast or a dialog.

```dart
//...
Future getSomeString() =>
    execute(
      _exampleRepository.getSomeString(),
      globalFailure: false,
    );
//...
```

## Navigation

**globalNavigationProvider** with **RouteAction** type can be used to execute push, pop and similar
navigation actions. Navigation can be used directly by updating **globalNavigationProvider** or by
using extension on WidgetRef class which initially provides **pushNamed**,
**pushReplacementNamed** and **pop** methods.
**BaseWidget** registers listener for **globalNavigationProvider** and therefore any change
triggers **execute** method of **RouteAction** object.

### Global navigation listener

```dart
void globalNavigationListener() {
  listen<RouteAction?>(
    globalNavigationProvider,
        (_, state) => state?.execute(read(baseRouterProvider)),
  );
}
```

To navigate from current to the next page it can be done like this:

```
ref.pushNamed(nextPageRouteName);
```

or to pop back to previous page:

```
ref.pop();
```

If more navigation actions are necessary, RouteAction can be subclassed with desired action and new
method can be added into BaseStateNotifier that will use that class. Also, BaseRouter can be
expanded with new navigation method and then implemented in the descendant class which will be used
in RouteAction descendant class.

Default navigation package being used is **GoRouter** and in **baseRouterProvider** its BaseRouter
subclass GoRouter is being instantiated.

## BaseWidget

The entire app is wrapped in **BaseWidget** which listens to:

* **globalFailureProvider**

* **globalNavigationProvider**

* **globalLoadingProvider**.

```dart
class BaseWidget extends ConsumerWidget {
  final Widget child;

  const BaseWidget({
    Key? key,
    required this.child,
  }) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // if you need context to showDialog or bottomSheet, use BaseRouter's navigatorContext because main context
    // won't work as BaseWidget is the first widget in builder method of MaterialApp.router so Navigator is not ready yet.
    // Be careful not to use it directly in build method (it is not ready yet), but in button callback or within
    // WidgetsBinding.instance.addPostFrameCallback.
    // final navigatorContext = ref.read(baseRouterProvider).navigatorContext;
    ref.globalFailureListener();
    ref.globalNavigationListener();
    final showLoading = ref.watch(globalLoadingProvider);
    return Stack(
      children: [
        child,
        if (showLoading) const BaseLoadingIndicator(),
      ],
    );
  }
}
```


# 📦 Dependencies
There are many useful packages that can significantly speed up the development. Here is the list of the essential packages that are recommended for inclusion in every project. Note that many of these packages come with a wide range of features beyond what is described here. While the primary functionalities are highlighted, feel free to explore and utilize their additional capabilities if they align well with your project's needs.

* **[either_dart](https://pub.dev/packages/either_dart)** for error handling using Either to express a type of value that can be either an error or an actual return value.

* **[hooks_riverpod](https://pub.dev/packages/hooks_riverpod)** for general state management.

* **[flutter_hooks](https://pub.dev/packages/flutter_hooks)** for managing simple state changes and animations, allowing for cleaner code and easier management of animation controllers.

* **[intl](https://pub.dev/packages/intl)** package for internationalization and localization facilities.

* **[build_runner](https://pub.dev/packages/build_runner)** is a build system for Dart code generation and modular compilation. In other words, a tool that invokes the code-generating code used to generate the repetitive and boilerplate code. 

* **[json_serializable](https://pub.dev/packages/json_serializable)** for generating JSON serialization/deserialization code.

* **[dio](https://pub.dev/packages/dio)** rich http client for easier communication with remote servers or APIs, supports Interceptors, Global configuration, FormData, Request Cancellation, File Downloading, Timeout etc.

* **[retrofit](https://pub.dev/packages/retrofit)** is a dio client generator. It manages the process of receiving, sending, and creating HTTP requests and responses.

* **[freezed](https://pub.dev/packages/freezed)** for creation of a union/sealed class. Very convenient when defining multiple states for notifiers. 

* **[equatable](https://pub.dev/packages/equatable)** for creating entities and models for the desired feature with properties, copyWith and equatable.

* **[flutter_flavorizr](https://pub.dev/packages/flutter_flavorizr)** used to create flavors. Allows you to quickly configure and define dynamic variables for each flavor in your project.

* **[state_notifier_test](https://pub.dev/packages/state_notifier_test)** used to easily write unit tests for riverpod's state_notifier subclasses

* **[mocktail](https://pub.dev/packages/mocktail)** used for the creation of mocks. Enables the tester to remove external dependencies from a test case by mocking them out.

* **[dart_code_metrics](https://pub.dev/packages/dart_code_metrics)** is a static analysis tool that helps you analyze and improve your code quality.

* **[pretty_dio_logger](https://pub.dev/packages/pretty_dio_logger)** is dio interceptor that logs network calls in a pretty, easy-to-read format.

* **[sentry_flutter](https://pub.dev/packages/sentry_flutter)** used for crash reporting.

* **[logger](https://pub.dev/packages/logger)** used for debug and info logging to a console with many options (e.g. to enable logging only in debug mode or non production environments)

* **[flutter_form_builder](https://pub.dev/packages/flutter_form_builder)** used for dealing with forms because it provides that the whole form (whether simple of complex) at once and get the whole validated data tree in the end

* **[form_builder_validators](https://pub.dev/packages/form_builder_validators)** used for field validation along with flutter_form_builder, offers many useful predefined validations


# ✅ Do's and ❌ Don'ts
Here, we will show some examples of the right and wrong ways to use parts of the code. This will help you understand better coding practices.


## Use **[gap](https://pub.dev/packages/gap)** rather than of Sized Box or Padding.

**gap** widget enhances layout design by providing a clear, dedicated solution for adding space, improving code readability and intent over the more versatile SizedBox. It offers convenience and simplicity, requiring only the size of the gap without additional properties, and adapts automatically to the orientation of Flex widgets like Row or Column.

### Bad:
```dart
Row(
  children: <Widget>[
    Icon(Icons.star),
    SizedBox(width: 20),
    Text('Star'),
    SizedBox(width: 20),
    Icon(Icons.star_border),
  ],
)

//or

Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Padding(
      padding: EdgeInsets.symmetric(vertical: 10), 
      child: Icon(Icons.star),
    ),
    Padding(
      padding: EdgeInsets.symmetric(vertical: 10),
      child: Text('Star Rating'),
    ),
    Padding(
      padding: EdgeInsets.symmetric(vertical: 10),
      child: Icon(Icons.star_border),
    ),
  ],
)
```

### Good:
```dart
Row(
  children: [
    Icon(Icons.star),
    Gap(20), // Clearly used for spacing
    Text('Star'),
    Gap(20), // Consistent and readable
    Icon(Icons.star_border),
  ],
)
```

## Use factory constructors
When building widgets in Flutter, factory constructors are preferable for their maintainability and scalability, especially as more styles or configurations are introduced, providing clearer, more readable code and aligning with object-oriented design principles.

### Bad:
```dart
class ExampleButton extends StatelessWidget {
  final VoidCallback onTap;
  final String label;
  final bool isPrimary;


  ExampleButton({
    Key? key,
    required this.onTap,
    required this.label,
    this.isPrimary = true, 
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    Color backgroundColor = isPrimary ? Colors.blue : Colors.grey;
    Color foregroundColor = isPrimary ? Colors.white : Colors.black;

    return ElevatedButton(
      onPressed: onTap,
      child: Text(label, style: TextStyle(color: foregroundColor)),
      style: ElevatedButton.styleFrom(primary: backgroundColor),
    );
  }
}
```

### Good::
```dart
class ExampleButton extends StatelessWidget {
  final VoidCallback onTap;
  final String label;
  final Color backgroundColor;
  final Color foregroundColor;

  // Private constructor
  const ExampleButton._({
    Key? key,
    required this.onTap,
    required this.label,
    required this.backgroundColor,
    required this.foregroundColor,
  }) : super(key: key);

  // Factory constructor for primary button
  factory ExampleButton.primary({
    Key? key,
    required VoidCallback onTap,
    required String label,
  }) {
    return ExampleButton._(
      key: key,
      onTap: onTap,
      label: label,
      backgroundColor: Colors.blue, 
      foregroundColor: Colors.white, 
    );
  }

  // Factory constructor for secondary button
  factory ExampleButton.secondary({
    Key? key,
    required VoidCallback onTap,
    required String label,
  }) {
    return ExampleButton._(
      key: key,
      onTap: onTap,
      label: label,
      backgroundColor: Colors.grey, 
      foregroundColor: Colors.black, 
    );
  }

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onTap,
      child: Text(label, style: TextStyle(color: foregroundColor)),
      style: ElevatedButton.styleFrom(primary: backgroundColor),
    );
  }
}
```

## Rename fold callback parameters

### Bad:
```dart
response.fold(
  (l) => state = BaseState.error(l),
  (r) => state = BaseState.data(r),
);
```

### Good:
```dart
response.fold(
  (failure) => state = BaseState.error(failure),
  (data) => state = BaseState.data(data),
);
```

## Use ref.watch inside a Provider
Reference: **https://riverpod.dev/docs/concepts/combining_providers#can-i-read-a-provider-without-listening-to-it**

### Bad:
```dart
final stateNotifierProvider = StateNotifierProvider.autoDispose<
    ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) => ExampleSimpleStateNotifier(
    ref.read(exampleRepositoryProvider),
    ref,
  ),
);
```

### Good:
```dart
final stateNotifierProvider = StateNotifierProvider.autoDispose<
    ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) => ExampleSimpleStateNotifier(
    ref.watch(exampleRepositoryProvider),
    ref,
  ),
);
```

## Don't use ref.read or ref.watch inside a Provider to reference another StateNotifier

### Bad:
```dart
final stateNotifierProvider = StateNotifierProvider.autoDispose<
    ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) => ExampleSimpleStateNotifier(
    ref.read(anotherStateNotifierProvider.notifier),
    ref,
  ),
);

final stateNotifierProvider = StateNotifierProvider.autoDispose<
    ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) => ExampleSimpleStateNotifier(
    ref.watch(anotherStateNotifierProvider.notifier),
    ref,
  ),
);
```

### Good:
```dart
final stateNotifierProvider = StateNotifierProvider.autoDispose<
    ExampleSimpleStateNotifier, ExampleSimpleState>(
      (ref) => ExampleSimpleStateNotifier(
    ref,
  ),
);
```

Just pass ref and use ref.read or ref.listen inside StateNotifier to reference another StateNotifier.


## Multi-Line Handler Functions

 if a handler (such as an event handler or callback) extends beyond a single line, it should be refactored into a separate function. This approach keeps the codebase clean, readable, and more maintainable. It 

### Bad:
```dart
void displayUserAges(List<User> users) {
  users.forEach((user) {
    int age = DateTime.now().year - user.birthYear;
    print('User ${user.name} is $age years old');
  });
}
```

### Good:
```dart
void displayUserAges(List<User> users) {
  users.forEach(displayAge);
}

void displayAge(User user) {
  int age = calculateAge(user.birthYear);
  print('User ${user.name} is $age years old');
}

int calculateAge(int birthYear) {
  return DateTime.now().year - birthYear;
}
```

## Use tear-off rather than expression
### Bad:
```dart
strings.forEach((element) => print(element));
```

### Good:
```dart
strings.forEach(print);
```

## Avoid large functions and widgets
Extract large functions into smaller functions.
Extract large widgets into multiple (private or reusable) widgets.
Use widget class rather than function returning widget!

### Bad:
```dart
Widget _exampleContainer() {
  return Container(child: Text('Hello, world!'));
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return _exampleContainer();
  }
}
```

### Good:
```Dart
class ExampleContainer extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(child: Text('Hello, world!'));
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ExampleContainer();
  }
}
```

## Guard statement
Exit a function early if certain conditions are not met

## Bad:
```dart
void processOrder(Order order) {
  if (order.isReadyForProcessing) {
    // Process the order
  } else {
    return;
  }
}
```

## Good:
```dart
void processOrder(Order order) {
  // Guard statement
  if (!order.isReadyForProcessing) return;
  // Process the order
}
```



# 🔍 Linter
In your IDE turn on "Format code on save" and "Organise imports on save" to make sure that your code is well-structured and your imports are organised in almost any moment. Also, set you line length to 80.

To make sure our code follows some good practices and recommendations, we use **flutter_lints** and **dart_code_metrics** packages and their rules which we fine tune in analysis_options.yaml file.

First, here are some main **flutter_lints** rules we use and then we will go through some useful **dart_code_metrics** rules as well:

  * prefer_single_quotes: using single ' quote instead of double " quote in the whole project to have consistency

  * avoid_print: use logger methods for logging instead

  * sized_box_for_whitespace: use SizedBox instead of Container if you only need width or height

  * parameter_assignments: avoid assigning new values to parameters of methods or functions

  * avoid_relative_lib_imports: avoid relative imports for files in lib/

Useful dart_code_metrics rules:

  * avoid-returning-widgets: this is performance related rule, it is always better to create new widget than returning a widget from the method

  * member-ordering:

      order:
      - public-fields
      - private-fields
      - constructors
      - public-methods
      - private-methods

   * to have clear ordering in each class, public and private fields on the top, then constructors and on the bottom public and private methods

  * prefer-trailing-comma: in helps in formatting the code when adding comma after the last parameter, exception is if everything can be displayed in a single line

  * prefer-match-file-name:\
    exclude:
    - *main.dart*
    to make it easier finding certain class you are looking for
    

## 📌 Constants
We try to hold all the constants under a variable name which describes their use and makes it clear what certain constant stands for.
* sizes: all sizes like margins, paddings and spacings we hold as static variables inside AppSizes class

```dart
abstract class AppSizes {
  static const double normalSpacing = 16;
}
```

* colors: all the colors in the app we define in AppColors class as static variables

```dart
abstract class AppColors {
  static final Color testColor = Color(0xFF000000);
}
```

* assets: images and similar assets located in the assets directory are referenced through AppImages class as static variables

```dart
abstract class ImageAssets {
  static const String imageFileName = '$imagePath/<image_file_name>';
}
```

## 🌍 Localization
For localization we use **[intl](https://pub.dev/packages/intl)** package (and Flutter Intl IDE plugin, see **[Extensions](../tips_and_tricks/extensions.md)** for more info) and to add our translations we create .arb files within l10n directory and then generated directory is created automatically and updates to dart files in it are made each time a change is made in one of our .arb files. These lines has to be added to MaterialApp to enable localization:

```dart
MaterialApp.router(
  ...
  localizationsDelegates: const [
    S.delegate,
    ...GlobalMaterialLocalizations.delegates,
  ],
  supportedLocales: const [
    Locale('en'), // here we define all the languages we want to support
  ],
)
```

After that, to access any string added to .arb files anywhere in the code, in currently selected language we can simply call **`S.current.<string_name>`**.



# ⚖️ EitherType
By using either_dart package, we always return Either from a repository, service or use case method  where left part is our custom Failure class and right part is expected result if execution of the method ends with success. 

## Advantages of Using `Either` for Failure Bubbling

Error bubbling is a programming technique where errors are passed up through the function call stack, allowing higher-level parts of the application to handle them appropriately, rather than dealing with them immediately where they occur.

This approach avoids the clutter and complexity often introduced by numerous **try-catch** statements, making the code more readable and easier to understand. It also centralizes error handling, allowing for more consistent and strategic management of exceptions at higher levels of the application, rather than dealing with them  at the point of occurrence. This results in a more structured and scalable way to handle errors.

### 1. Separation of Concerns
- **Decoupling Logic and Error Handling**: Allows separation of core business logic from error handling, enhancing code cleanliness and readability.
- **Centralized Error Handling**: Facilitates handling errors at a higher level, useful in UI scenarios for displaying error messages or logging.

### 2. Improved Code Maintainability
- **Predictable Functions**: Functions returning `Either` have clear, predictable outcomes, simplifying code understanding.
- **Easier Refactoring and Testing**: Decoupling from error handling makes functions easier to refactor and test, allowing for focused unit tests on success and failure scenarios.

### 3. Robust Error Handling
- **Handling Unknown Failures**: Acknowledges failures without needing immediate specifics, useful in complex systems where not every failure can be anticipated.
- **Flexibility in Error Propagation**: Allows errors to bubble up to suitable layers for handling.

### 4. Enhanced User Experience
- **Consistent Error Reporting**: Ensures a unified approach to error reporting, whether in logging, UI feedback, or specific actions in response to failures.



This is the basic Either response ```Either<Failure, T>``` and because our repository, service and use case methods are async almost exclusively we use the following alias as a return type

```typedef EitherFailureOr<T> = Future<Either<Failure, T>>;```

Here is an example how this can be used when declaring a method and how to call that same method:

```dart
  // use  case
  EitherFailureOr<Weather> call() async {
    final hasPermission = await _permisisonService.checkLocationPermission();
    if (hasPermission.isLeft) return Left(hasPermission.left);

    final location = _locationService.getLocation();
    return location.fold(
      (failure) => Left(failure),
      _getWeatherForLocation,
    );
  }
    EitherFailureOr<Weather> _getWeatherForLocation(Location location) =>
      _weatherRepository.getWeatherFor(
        longitude: location.longitude,
        latitude: location.latitude,
      );
  
  // calling use case
  final result = await _getLocalWeather();
  result.fold(
      (failure) {
        // do something with your failure
      },
      (weather) {
        // do something with your data
      }
  );
```

In this example you can see how a method can throw some exception but it will be handled right away and the caller will just get a wrapped response with either failure or expected result in it.\
In general, failure can be handled in two ways, by passing it to an error state in our notifier or by using a global error handling which will be explained in the following chapter.


# ❌ Failure
This is how Failure class looks like that all our repository, service and use case methods return when execution of the method fails for any reason.

```dart
/// Failure class that represents some kind of error that occurs in the app and being passed to UI
class Failure extends Equatable {
  /// title of the Failure which can be shown to user
  final String title;

  /// bool that says if this Failure is a critical one or not and according to it can be displayed to user in a different manner
  final bool isCritical;

  /// error that can be caught by some try catch block, useful for debugging
  final dynamic error;

  /// stackTrace of the [error] that can be caught by some try catch block, also useful for debugging
  final StackTrace? stackTrace;

  /// uniqueKey set by [BaseStateNotifier.setGlobalFailure] method to trigger [globalFailureProvider] each time
  final UniqueKey? uniqueKey;

  const Failure._({
    required this.title,
    this.isCritical = false,
    this.error,
    this.stackTrace,
    this.uniqueKey,
  });

  /// Generic Failure constructor with default title if not provided
  factory Failure.generic({
    String? title,
    bool isCritical = false,
    dynamic error,
    StackTrace? stackTrace,
    UniqueKey? uniqueKey,
  }) =>
      Failure._(
        title: title ?? S.current.unknown_error_occurred,
        isCritical: isCritical,
        error: error,
        stackTrace: stackTrace,
        uniqueKey: uniqueKey,
      );

  Failure copyWith({
    String? title,
    bool? isCritical,
    dynamic error,
    StackTrace? stackTrace,
    UniqueKey? uniqueKey,
  }) =>
      Failure._(
        title: title ?? this.title,
        isCritical: isCritical ?? this.isCritical,
        error: error ?? this.error,
        stackTrace: stackTrace ?? this.stackTrace,
        uniqueKey: uniqueKey ?? this.uniqueKey,
      );

  @override
  List<Object?> get props => [
        title,
        isCritical,
        error,
        stackTrace,
        uniqueKey,
      ];

  @override
  bool? get stringify => true;
}
```

## Example
Easily define custom failures by extending the Failure class.

```dart
class LocationFailure extends Failure {
  const LocationFailure()
      : super(title: 'Could not fetch location. Please try again later.');
}
```


# 🌐 Global error handling
By explaining how EitherType is being used and seeing what attributes and methods Failure class has, now we can examine how we can handle global errors in the project. We define globalFailureProvider which is of type StateProvider and it is of Failure optional type.

```dart
final globalFailureProvider = StateProvider<Failure?>((_) => null);
```

Then we define globalFailureListener() method as an extension to WidgetRef class where globalFailureListener() method we can globally decide how we want to handle all the failures (snackbar, dialog, etc.):

```dart
void globalFailureListener() {
  listen<Failure?>(globalFailureProvider, (_, failure) {
    if (failure == null) return;
    //Show global error
    logError('''showing ${failure.isCritical ? '' : 'non-'}critical failure with title ${failure.title},
          error: ${failure.error},
          stackTrace: ${failure.stackTrace}
      ''');
  });
}
```

In BaseWidget ```ref.globalFailureListener();``` is called within build method. globalFailureProvider can be accessed directly with ```ref``` but also BaseStateNotifier and SimpleStateNotifier classes define setGlobalFailure() method to make it even more convenient:

```dart
  @protected
  void setGlobalFailure(Failure? failure) {
    clearGlobalLoading();
    ref
        .read(globalFailureProvider.notifier)
        .update((state) => failure?.copyWith(uniqueKey: UniqueKey()));
  }
```

Then in our notifier which extends BaseStateNotifier or SimpleStateNotifier we can simply call setGlobalFailure() whenever we want and pass our Failure object to show it to the user.


# 📝 Flutter FormBuilder

**[flutter_form_builder](https://pub.dev/packages/flutter_form_builder)** package is a c efficient library for creating forms in Flutter applications. It offers a range of features:

- **Variety of Input Fields**: Includes text, numbers, dates, dropdowns, sliders, switches, checkboxes, and radio buttons.
- **Data Validation**: Supports built-in validation for common input requirements, simplifying data accuracy and reliability.
- **Customization**: Allows customization of form fields to match specific design and functionality needs.
- **State Management**: Automates the state handling of form fields, tracking changes and validations.
- **Dynamic Forms**: Supports forms that adapt based on user interactions or other conditions.
- **Ease of Use**: Integrates seamlessly with Flutter, reducing boilerplate code and simplifying form creation.
- **Global Key Access**: Enables easy access to the form's state and data.
- **Accessibility and Internationalization**: Supports features for accessibility and multilingual applications.

Flutter FormBuilder significantly streamlines the process of form creation in Flutter, making it a valuable tool for developers.

Here is an example how to create and handle forms with FormBuilder:


  #### Form config example

```dart

/*
Provider Setup: exampleUserFormMapperProvider is a 
Riverpod provider that maps form data to an ExampleUser 
object using the ExampleUserForm.userFromJson function */
final exampleUserFormMapperProvider = Provider<FormMapper<ExampleUser>>(
  (_) => ExampleUserForm.userFromJson,
);


/*
Form Keys in ExampleUserForm: This class defines keys 
(firstNameKey, lastNameKey, etc.) to identify and manage form fields.
*/
abstract class ExampleUserForm {
  static const firstNameKey = 'firstName';
  static const lastNameKey = 'lastName';
  static const genderKey = 'gender';
  static const birthdayKey = 'birthday';

/*
User Creation: The userFromJson method in ExampleUserForm 
converts form data into an ExampleUser instance by mapping 
each form field key to the corresponding user attribute.
*/
  static ExampleUser userFromJson(Map<String, dynamic> formMap) => ExampleUser(
        formMap[firstNameKey],
        formMap[lastNameKey],
        formMap[birthdayKey],
        formMap[genderKey],
      );

  /*
 Validation Functions: ExampleUserForm includes validation 
 methods like minLengthName, maxLengthName, and isRequired, 
 utilizing FormBuilderValidators for enforcing form field rules.
  */

  static String? Function(T?) minLengthName<T>() =>
      FormBuilderValidators.minLength(2, errorText: 'Nebu islo min');

  static String? Function(T?) maxLengthName<T>() =>
      FormBuilderValidators.maxLength(6, errorText: 'Nebu islo max');

  static String? Function(T?) isRequired<T>() =>
      FormBuilderValidators.required(errorText: 'Ovo polje je obavezno');
}
```

  #### Handling and submitting form data

  When the form is submitted, **submitForm** is called with the form data. This method uses the **_userFormMapper** to transform the form data into an **ExampleUser** object, which can then be used for further processing, such as sending to an API.

  This setup ensures a clean **separation of concerns**, where **FormExampleStateNotifier** is solely responsible for handling the form submission logic, making the code more maintainable and testable.

  ```dart
final formExampleNotifierProvider =
    StateNotifierProvider<FormExampleStateNotifier, void>(
  (ref) => FormExampleStateNotifier(
    ref.watch(exampleUserFormMapperProvider),
    ref,
  ),
);

class FormExampleStateNotifier extends SimpleStateNotifier<void> {
  final FormMapper<ExampleUser> _userFormMapper;

  FormExampleStateNotifier(this._userFormMapper, Ref ref) : super(ref, null);

  void submitForm(Map<String, dynamic> formMap) {
    final user = _userFormMapper(formMap);
    print('Sending user to API: $user');
  }
}
  ```
  
## Form Submission Logic and state refreshing:
Checks if the form is valid using **formKey.currentState?.saveAndValidate().**
If valid, it retrieves the form data as a map (formMap) and triggers the submitForm method on the formExampleNotifierProvider's notifier, effectively processing the form data.


**_refreshNextEnabled** is a method that updates the isNextEnabled state provider.
It uses WidgetsBinding.instance.addPostFrameCallback to ensure the state is updated after the build process, setting the state based on the current form's validity (formKey.currentState?.isValid ?? false). This affects the enabled state of the floating action button.


  ```dart

final isNextEnabled = StateProvider<bool>((_) => false);

class FormExamplePage extends ConsumerWidget {
  static const routeName = '/form-example-page';

  final formKey = GlobalKey<FormBuilderState>();

  FormExamplePage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Forms'),
      ),
      body: Center(
        child: FormBuilder(
          key: formKey,
          onChanged: () => _refreshNextEnabled(ref),
          child: Column(
            children: [
              FormBuilderTextField(
                autovalidateMode: AutovalidateMode.onUserInteraction,
                name: ExampleUserForm.firstNameKey,
                validator: FormBuilderValidators.compose([
                  ExampleUserForm.minLengthName(),
                  ExampleUserForm.maxLengthName(),
                ]),
                style: Theme.of(context).textTheme.bodyMedium,
              ),
              FormBuilderTextField(
                autovalidateMode: AutovalidateMode.onUserInteraction,
                name: ExampleUserForm.lastNameKey,
                validator: FormBuilderValidators.compose([
                  ExampleUserForm.minLengthName(),
                  ExampleUserForm.maxLengthName(),
                ]),
                style: Theme.of(context).textTheme.bodyMedium,
              ),
              FormBuilderDateTimePicker(
                name: ExampleUserForm.birthdayKey,
                validator: FormBuilderValidators.compose([
                  FormBuilderValidators.required(),
                ]),
                autovalidateMode: AutovalidateMode.onUserInteraction,
                inputType: InputType.date,
                style: Theme.of(context).textTheme.bodyMedium,
              ),
              FormBuilderField<ExampleGender>(
                name: ExampleUserForm.genderKey,
                validator: FormBuilderValidators.compose([
                  ExampleUserForm.isRequired(),
                ]),
                autovalidateMode: AutovalidateMode.onUserInteraction,
                builder: (field) => Column(
                  children: [
                    DropdownButton<ExampleGender>(
                      items: ExampleGender.values
                          .map((gender) => DropdownMenuItem<ExampleGender>(
                                value: gender,
                                child: Text(
                                  gender.name,
                                  style: Theme.of(context).textTheme.bodyMedium,
                                ),
                              ))
                          .toList(),
                      selectedItemBuilder: (context) => ExampleGender.values
                          .map((gender) => DropdownMenuItem<ExampleGender>(
                                value: gender,
                                child: Text(
                                  gender.name,
                                  style: Theme.of(context).textTheme.bodyMedium,
                                ),
                              ))
                          .toList(),
                      onChanged: (value) {
                        field.didChange(value);
                      },
                      value: field.value,
                    ),
                    if (field.hasError && !field.isValid)
                      Text(
                        field.errorText!,
                        style: Theme.of(context)
                            .textTheme
                            .bodyMedium
                            ?.copyWith(color: Colors.red),
                      ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          if (formKey.currentState?.saveAndValidate() ?? false) {
            final formMap = formKey.currentState!.value;
            ref.read(formExampleNotifierProvider.notifier).submitForm(formMap);
          } else {
            print('validation failed');
          }
        },
        tooltip: 'Increment',
        child: ref.watch(isNextEnabled)
            ? const Icon(Icons.add)
            : const Icon(Icons.abc_sharp),
      ),
    );
  }

  void _refreshNextEnabled(WidgetRef ref) => WidgetsBinding.instance
      .addPostFrameCallback((_) => ref.read(isNextEnabled.notifier).state =
          formKey.currentState?.isValid ?? false);
}
  ```


# 🧱 Bricks

[![Powered by Mason](https://img.shields.io/endpoint?url=https%3A%2F%2Ftinyurl.com%2Fmason-badge)](https://github.com/felangel/mason)

Mason package is a tool designed for Flutter developers to help with boilerplate code generation. It streamlines the development process by automating the creation of repetitive code patterns. Below is an overview of its features and usage:

## 🔨 Features

- **Boilerplate Code Generation:** 
  Mason allows defining templates (or "bricks") for common code patterns or file structures. These bricks can be reused across different projects or shared with other developers.

- **Customizable Templates:** 
  Create custom templates for various needs such as UI components, data models, services, or even entire features. Templates can include variables and logic for customization at the time of generation.

- **Command Line Interface (CLI) Tool:** 
  Mason is accessible via a CLI, making it easy to integrate into your development workflow. Generate code directly from your terminal, saving time and reducing manual errors.


## ⚙️ Setup
Install `mason_cli` from pub.dev

```dart
dart pub global activate mason_cli
```

Verify your setup by running the `mason` command in terminal

Output should look like this:

```dart
🧱  mason • lay the foundation!
Usage: mason <command> [arguments]
Global options:
-h, --help       Print this usage information.
    --version    Print the current version.
Available commands: ...
```

Once `mason_cli`` is installed, we can use the init command to initialize mason in the current directory. This will generate a mason.yaml and allow mason to work with bricks scoped locally within the workspace.

```dart
mason init
```

Now that we have a mason.yaml, we can uncomment the "feature_scaffold" brick

```yaml
bricks:
  feature_scaffold:
    git:
      url: https://github.com/DMesek/feature_scaffold.git
```

Then, we can use the get command to install all bricks defined in the nearest parent mason.yaml.

```dart
mason get
```

Running `mason get` should result in output that looks like:

```dart
mason get
✓ Got bricks (22ms)
```


# Feature Scaffold brick

To simplify the implementation of new features and maintain consistency with the rest of the application's codebase, we have created a feature_scaffold brick.


## 🚀 How to use 

```
mason make feature_scaffold --project_name ${projectName} --feature_name ${featureName} --entity_name ${entity} --with_service_layer true --service_name ${serviceName}
```

## 📊 Variables 

| Variable       | Description                    | Default       | Type      |
|----------------|--------------------------------|---------------| --------- |
| `project_name` | The name of the project        | app           | `string`  |
| `feature_name`         | The name of the feature       | feature | `string`  |
| `entity_name`       | Name of the main domain entity | user          | `string`  |
| `with_service_layer` | Does your feature require a service layer?        | false         | `boolean`  |
| `service_name` | The name of the service        | service         | `string`  |

## 📤 Outputs 

```
mason make feature_scaffold --project_name example --feature_name weather --entity_name weather --with_service_layer true --service_name location
```

```
└── weather
    ├── data
    │   ├── mappers
    │   │   └── weather_entity_mapper.dart
    │   ├── models
    │   │   ├── weather_response.dart
    │   ├── remote_data_sources
    │   │   └── weather_remote_data_source.dart
    │   ├── repositories
    │   │   └── weather_repository_impl.dart
    │   └── services
    │       └── location_service_impl.dart
    ├── di.dart
    ├── domain
    │   ├── entities
    │   │   └── weather.dart
    │   ├── repositories
    │   │   └── weather_repository.dart
    │   ├── services
    │   │   └── location_service.dart
    │   └── usecases
    │       └── weather_use_case.dart
    └── presentation
        ├── notifiers
        │   └── weather_notifier.dart
        └── pages
            └── weather_page.dart
```

Check out the entire example [here](https://bitbucket.org/sbetroisdorf/flutter_architecture/src/master/example/lib/features/weather/).


# 🧪 Introduction to testing
Testing in Flutter is essential for ensuring the reliability, functionality, and quality of applications. In Flutter, there are mainly three types of tests: Unit Tests, Widget Tests, and Integration Tests.

- **Unit Tests** are used to verify the logic of individual functions, methods, or classes. They are the simplest to write and the quickest to run, making them ideal for testing small parts of the code in isolation. 

- **Widget Tests**, also known as component tests, are slightly more complex. They focus on individual UI components, testing the widget's behavior and appearance without running the entire app. This includes checking if widgets present the expected UI elements when given specific inputs and if they interact correctly with user actions. 

- **Integration** Tests are the most comprehensive, running the complete app to verify that all the parts work together as expected. These tests simulate real user interactions, covering complete user flows from start to finish.

**Current minimum is to write unit tests.**

## 📂 Organizing tests

The folder structure of unit tests should be the same as the folder structure of  code. The name of the test file should be the same as the name of the code file, with the _test suffix added 

`(lib/features/weather/data/repositories/weather_repository.dart -> test/features/weather/data/repositories/weather_repository_test.dart)`




# 🧪 Unit Testing
Unit testing is an essential aspect of Flutter development. It involves testing individual units or components of a Flutter application in isolation from others. The primary goal of unit testing is to validate that each part of the software performs as designed. This section gives an overview of unit testing in Flutter, including its importance, how to set it up, and best practices.

## ❕ Importance of Unit Testing
Unit tests play a crucial role in ensuring the quality and reliability of an application. They:

- **Verify Functionality:** Ensure each component functions correctly.
- **Facilitate Refactoring:** Protect against regressions during code modifications.
- **Improve Code Quality:** Promote modular and maintainable code development.
- **Aid in Documentation:** Serve as a guide for how parts of the application should behave.

A unit test has three phases:

* **Arrange** – create the object of the unit that is being tested, prepare prerequisites, and arrange success or Failure for the case that is being tested
* **Act** – call the methods, and assign the result variable with a value returned from the component being tested under the given conditions
* **Assert** – verify whether the unit behaves as expected, and we may assert an outcome by checking if the result from the act part matches the one we expect and have prepared in arrange part using expect() function or expect a method to be called using a verify() function

## Data Layer Tests

#### Mappers Test
Mappers are responsible for converting data formats. This document will cover testing strategies for ensuring mappers accurately transform data between models and entities.

```dart
const testWeather = Weather(
  humidity: 1,
  pressure: 2,
  temp: 3.0,
);
final testWeatherResponse = WeatherResponse(TemperatureInfoResponse(3.0, 2, 1));

void main() {
  test(
    'Should map WeatherResponse to appropriate Weather entity.',
    () async {
      final container = ProviderContainer();

      expect(
        container
            .read(weatherEntityMapperProvider)
            .responseMapper(testWeatherResponse),
        testWeather,
      );
    },
  );

  test(
    'Should not have any request mapper available',
    () async {
      final container = ProviderContainer();

      expect(
        container.read(weatherEntityMapperProvider).requestMapper,
        null,
      );
    },
  );
}
```


#### Repositories Test
Repositories abstract the data source from the rest of the application. Testing repositories involves ensuring that data operations are performed correctly.

```dart
class MockedApiClient extends Mock implements WeatherRemoteDataSource {}

Weather _mockedResponseMapper(WeatherResponse response) => Weather(
      humidity: 1,
      pressure: 2,
      temp: 3.0,
    );

void main() {
  late WeatherRemoteDataSource _mockedClient;
  late WeatherRepository weatherRepository;
  setUp(() {
    _mockedClient = MockedApiClient();
    weatherRepository = WeatherRepositoryImpl(
      _mockedClient,
      (
        responseMapper: _mockedResponseMapper,
        requestMapper: null,
      ),
    );
  });

  group('getWeatherFor', () {
    test(
      'should return Right(Weather) when apiClient returns response',
      () async {
        when(() => _mockedClient.getWeatherFor(
                latitude: any(named: 'latitude'),
                longitude: any(named: 'longitude')))
            .thenAnswer((_) async => testWeatherResponse);

        final result =
            await weatherRepository.getWeatherFor(longitude: 1, latitude: 2);
        expect(result, Right(testWeather));
      },
    );

    test(
      'should return Left(Failure.generic) when apiClient throws error',
      () async {
        when(() => _mockedClient.getWeatherFor(
                latitude: any(named: 'latitude'),
                longitude: any(named: 'longitude')))
            .thenThrow(UnimplementedError());

        final result =
            await weatherRepository.getWeatherFor(longitude: 1, latitude: 2);
        expect(result, Left(Failure.generic()));
      },
    );
  });
}
```


### Services Test
Services in the data layer often interact with external resources. These tests will ensure that these services correctly handle data and manage communication with these resources.

```dart

class MockGeolocator extends Mock implements GelocatorWrapper {}

final _mockLocationMapper = (
  responseMapper: (_) => Location(longitude: 1, latitude: 2),
  requestMapper: null,
);

void main() {
  late GelocatorWrapper _mockGeolocator;
  late LocationService _locationService;

  setUp(() {
    _mockGeolocator = MockGeolocator();
    _locationService = LocationServiceImpl(
      _mockLocationMapper,
      _mockGeolocator,
    );
  });

  test(
    'should return mapepd Location when Geolocator returns user position',
    () async {
      when(() => _mockGeolocator.currentPosition).thenAnswer(
        (_) async => testPosition,
      );

      final result = await _locationService.getLocation();

      expect(result, const Right(testLocation));
    },
  );

  test(
    'should return Failure.timeout when geolocator throws TimeoutException',
    () async {
      when(() => _mockGeolocator.currentPosition)
          .thenThrow(TimeoutException('message'));

      final result = await _locationService.getLocation();

      expect(result, const Left(LocationFailure()));
    },
  );
}
```

### Domain Layer Tests

#### Use Cases Tests
Use cases encapsulate the business logic. Testing use cases involves ensuring that the business rules are correctly implemented and yield expected results.

```dart

class MockedWeatherRepository extends Mock implements WeatherRepository {}

class MockedLocationService extends Mock implements LocationService {}

class MockedPermissionService extends Mock implements PermisisonService {}

final testLocation = Location(longitude: 1, latitude: 2);

void main() {
  late WeatherRepository _mockedWeatherRepository;
  late LocationService _mockedLocationService;
  late PermisisonService _mockedPermissionService;
  late GetLocalWeatherUseCase _getLocalWeather;

  setUp(() {
    _mockedWeatherRepository = MockedWeatherRepository();
    _mockedLocationService = MockedLocationService();
    _mockedPermissionService = MockedPermissionService();
    _getLocalWeather = GetLocalWeatherUseCase(
      _mockedWeatherRepository,
      _mockedLocationService,
      _mockedPermissionService,
    );
  });

  void _setupSuccess() {
    when(() => _mockedWeatherRepository.getWeatherFor(
          longitude: any(named: 'longitude'),
          latitude: any(named: 'latitude'),
        )).thenAnswer((_) async => Right(testWeather));
    when(() => _mockedLocationService.getLocation())
        .thenAnswer((_) async => Right(testLocation));
    when(() => _mockedPermissionService.checkLocationPermission())
        .thenAnswer((_) async => const Right(Unit()));
  }

  test(
    'should pass in location from locationService to weatherRepository.',
    () async {
      _setupSuccess();

      await _getLocalWeather();

      verify(() => _mockedWeatherRepository.getWeatherFor(
          longitude: testLocation.longitude, latitude: testLocation.latitude));
    },
  );

  test(
    'should return weather for current location when location permission is enabled and weatherRepository returns success.',
    () async {
      _setupSuccess();

      final result = await _getLocalWeather();

      expect(Right(testWeather), result);
    },
  );

  test(
    'should propagate failure when weatherRepository returns failure.',
    () async {
      when(() => _mockedWeatherRepository.getWeatherFor(
            longitude: any(named: 'longitude'),
            latitude: any(named: 'latitude'),
          )).thenAnswer((_) async => Left(Failure.generic()));
      when(() => _mockedLocationService.getLocation())
          .thenAnswer((_) async => Right(testLocation));
      when(() => _mockedPermissionService.checkLocationPermission())
          .thenAnswer((_) async => const Right(Unit()));

      final result = await _getLocalWeather();

      expect(Left(Failure.generic()), result);
    },
  );

  test(
    'should propagate failure when permissionService returns failure.',
    () async {
      when(() => _mockedPermissionService.checkLocationPermission())
          .thenAnswer((_) async => Left(LocationPermissionFailure.denied()));

      final result = await _getLocalWeather();

      expect(Left(LocationPermissionFailure.denied()), result);
    },
  );
}
```
### Presentation Layer Tests

#### Notifier Tests
Notifiers control the state of the UI. These tests should verify that the UI responds correctly to various state changes and interactions.

```dart
class MockedWeatherUseCase extends Mock implements GetLocalWeatherUseCase {}

void main() {
  late ProviderContainer providerContainer;
  final _mockedWeatherUseCase = MockedWeatherUseCase();
  final provider = BaseStateNotifierProvider<WeatherNotifier, Weather>(
    (ref) => WeatherNotifier(
      _mockedWeatherUseCase,
      ref,
    ),
  );

  group('weather', () {
    stateNotifierTest<WeatherNotifier, BaseState<Weather>>(
      'should emit [BaseLoading, BaseData] when use case returns result',
      setUp: () {
        when(_mockedWeatherUseCase.call).thenAnswer(
          (_) async => const Right(testWeather),
        );
        providerContainer = ProviderContainer();
      },
      build: () => providerContainer.read(provider.notifier),
      actions: (stateNotifier) => stateNotifier.getLocalWeather(),
      expect: () => [
        const BaseState<Never>.loading(),
        const BaseState.data(testWeather),
      ],
    );

    stateNotifierTest<WeatherNotifier, BaseState<Weather>>(
      'should emit [BaseLoading, BaseError] when use case returns failure',
      setUp: () {
        when(_mockedWeatherUseCase.call).thenAnswer(
          (_) async => Left(Failure.generic()),
        );
        providerContainer = ProviderContainer();
      },
      build: () => providerContainer.read(provider.notifier),
      actions: (stateNotifier) => stateNotifier.getLocalWeather(),
      expect: () => [
        const BaseState<Never>.loading(),
        BaseState<Weather>.error(Failure.generic()),
      ],
    );
  });
}
```

#### Form Tests

Flutter form tests should focus on verifying correct data mapping from form fields to data models and ensuring robust field validation, including custom rules. Additionally, they should confirm the proper functioning of form submission and state management, ensuring that user interactions lead to expected behaviors and state updates.

```dart
final testUserForm = {
  ExampleUserForm.firstNameKey: 'John',
  ExampleUserForm.lastNameKey: 'Doe',
  ExampleUserForm.genderKey: ExampleGender.male,
  ExampleUserForm.birthdayKey: DateTime(2023, 1, 1),
};

final testExampleUser =
    ExampleUser('John', 'Doe', DateTime(2023, 1, 1), ExampleGender.male);

void main() {
  test(
    'Should map UserForm to appropriate ExampleUser entity.',
    () async {
      final container = ProviderContainer();

      expect(
        container.read(exampleUserFormMapperProvider)(testUserForm),
        testExampleUser,
      );
    },
  );
}
```

## 🛠️ Best Practices
- **Isolate Tests**: Ensure each unit test is independent of others. Use mock objects or fake classes to isolate the component being tested.
- **Test One Thing**: at a Time: Each test should verify a single behavior or aspect of a component.
- **Readable and**: Descriptive: Write tests in a way that they describe what they are testing. The test names should be self-explanatory.
- **Check for Both**: Positive and Negative Cases: Test how the component behaves under both expected and unexpected conditions.
- **Run Tests Frequently**: Regularly run your unit tests to catch regressions or failures early.


# 🔌 Extensions
## VS Code useful extension

#### Our extensions:

- [ ] **Flutter Architect: Create Feature Scaffold**: Creates feature scaffold based on clean architecture
- [ ] **Flutter Architect: Generate Code Coverage Report**: Generates code coverage report

#### How to install them: 

**Step 1:** Download the **vsix** file from [here](https://4ofthem-my.sharepoint.com/personal/dmesek_4ofthem_eu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fdmesek%5F4ofthem%5Feu%2FDocuments%2FVSCode%20Extensions&ga=1).

**Step 2:** Install the **vsix** extension to vscode:

<img src="../flutter_handbook/assets/install_guide.png"/>

**Step 3:** Open the command pallete (cmd+shift+p) and type **Flutter Architect**.

#### Other useful extensions 

* **[Flutter Intl](https://marketplace.visualstudio.com/items?itemName=localizely.flutter-intl):** 
   An extension that simplifies internationalization in Flutter projects, offering automatic string translation and locale handling tools.

* **[Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens):** 
   Enhances code debugging by highlighting errors, warnings, and other diagnostic messages directly in the editor for improved code quality and productivity.

* **[Pubspec Assist](https://marketplace.visualstudio.com/items?itemName=jeroen-meijer.pubspec-assist):** 
   Easily add dependencies to your Flutter project's `pubspec.yaml` file directly from VS Code, streamlining package management.

* **[GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens):** 
   Supercharges the Git capabilities built into Visual Studio Code, helping visualize code authorship through Git blame annotations and detailed logs.

* **[Flutter Code Select](https://marketplace.visualstudio.com/items?itemName=chadwickblack.flutter-code-select):** 
   A useful tool for Flutter development that enables quick navigation to code files via a command palette, enhancing coding efficiency.

## Android Studio Useful extension
* **[Flutter Intl](https://plugins.jetbrains.com/plugin/13666-flutter-intl)** - i18n plugin creates a binding between translations from .arb files and Flutter app. It generates boilerplate code for official Dart Intl library and adds auto-complete for keys in Dart code.
* **[Flutter Enhancement Suite](https://plugins.jetbrains.com/plugin/12693-flutter-enhancement-suite)** - easy-to-use tools for managing your pubspec.yaml, snippets & more
* **[GitToolBox](https://plugins.jetbrains.com/plugin/7499-gittoolbox)** - plugin for various helpful things while working with git, among others, git blame display, git status display and much more
* **[Rainbow Brackets](https://plugins.jetbrains.com/plugin/10080-rainbow-brackets)** - as the name says, have each bracket in your code showed in a different color to make the code more readable


# 📜 Code Snippets

To import these snippets in VS Code: 
1. Open the command palette(**Ctrl+Shift+P**) in Visual Studio Code.
2. Type **Snippets: Configure User Snippets** and select it from the options.
3. From the list of languages, select **'Dart'**.
4. In the **dart.json** file, simply copy paste the code below into Global Snippets File

```json
{
  "Text Theme": {
    "prefix": "tt",
    "description": "Text Theme",
    "body": "Theme.of(context).textTheme"
  },

  "Border Radius": {
    "prefix": "bradius",
    "description": "Border Radius",
    "body": ["const BorderRadius.all(Radius.circular(${1:radius}))"]
  },

  "Part statement": {
    "prefix": "ptg",
    "description": "Generated part statement",
    "body": ["part '${TM_FILENAME_BASE}.g.dart'"]
  },

  "Part 'Freezed' statement": {
    "prefix": "ptf",
    "description": "Freezed part statement",
    "body": ["part '${TM_FILENAME_BASE}.freezed.dart'"]
  },

  "Freezed Data Class": {
    "prefix": "fdataclass",
    "description": "Freezed Data Class",
    "body": [
      "import 'package:freezed_annotation/freezed_annotation.dart'",
      "",
      "part '${TM_FILENAME_BASE/(.*)/${1:/lowercase}/g}.freezed.dart'",
      "part '${TM_FILENAME_BASE/(.*)/${1:/lowercase}/g}.g.dart'",
      "@freezed",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} with _$${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} {",
      "\tconst ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}._()",
      "\tconst factory ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}(${2}) = _${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}",
      "}"
    ]
  },

  "Freezed Union": {
    "prefix": "funion",
    "description": "Freezed Union",
    "body": [
      "@freezed",
      "class ${1:Union} with _$${1:Union} {",
      "\tconst ${1:Union}._()",
      "\tconst factory ${1:Union}.${2}(${4}) = ${3}",
      "}"
    ]
  },

  "Freezed Union Case": {
    "prefix": "funioncase",
    "description": "Freezed Union Case",
    "body": ["const factory ${1:Union}.${2}(${4}) = ${3}"]
  },

  "Import mocks statement": {
    "prefix": "mocks",
    "description": "Mocks statement",
    "body": ["import '${TM_FILENAME_BASE}.mocks.dart'"]
  },

  "From JSON": {
    "prefix": "fromJson",
    "description": "From JSON",
    "body": ["factory ${1}.fromJson(Map<String, dynamic> json) => _$${1}FromJson(json)"]
  },

  "To JSON": {
    "prefix": "tojson",
    "description": "To JSON",
    "body": ["Map<String, dynamic> toJson() => _$${1}ToJson(this)"]
  },

  "Class with filename": {
    "prefix": "classfile",
    "description": "Class with filename",
    "body": ["class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} {${1}}"]
  },

  "Factory Constructor with Fields": {
    "prefix": "factory",
    "description": "Factory Constructor",
    "body": [
      "factory ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}.${2:ConstructorName}({required ${3:FieldType} ${4:FieldName}, required ${5:FieldType} ${6:FieldName}}) =>",
      "\t\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}._(",
      "\t\t\t\t${4:FieldName}: ${4:FieldName}",
      "\t\t\t\t${6:FieldName}: ${6:FieldName}",
      "\t\t\t\t// Add other fields here",
      "\t\t)"
    ]
  },

  "Consumer Stateless Widget": {
    "prefix": "consumerWidget",
    "description": "ConsumerStatelessWidget",
    "body": [
      "class $1 extends ConsumerWidget {",
      "\tconst $1({super.key})",
      "\t@override",
      "\tWidget build(BuildContext context, WidgetRef ref) {",
      "\t\treturn Container()",
      "\t}",
      "}"
    ]
  },

  "Consumer Stateful Widget": {
    "prefix": "consumerStatefulWidget",
    "description": "ConsumerStatefulWidget",
    "body": [
      "class $1 extends ConsumerStatefulWidget {",
      "  const $1({super.key});",
      "  @override",
      "  ConsumerState<ConsumerStatefulWidget> createState() => _$1State();",
      "}",
      "class _$1State extends ConsumerState<$1> {",
      "  @override",
      "  Widget build(BuildContext context) {",
      "    return Container();",
      "  }",
      "}"
    ]
  },

  "Hook Consumer Stateless Widget": {
    "prefix": "hookConsumerWidget",
    "description": "HookConsumerWidget",
    "body": [
      "class $1 extends HookConsumerWidget {",
      "  const $1({super.key});",
      "  @override",
      "  Widget build(BuildContext context, WidgetRef ref) {",
      "    return Container();",
      "  }",
      "}"
    ]
  },

  "Generic Entity Mapper": {
    "prefix": "entitymapper",
    "description": "Generic Entity Mapper",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}EntityMapperProvider =",
      "\t\tProvider<EntityMapper<${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}, ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}Response>>(",
      "\t(ref) => (",
      "\t\tresponseMapper: (response) => ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}(",
      "\t\t\t\t// TODO: Add initialization fields",
      "\t\t\t\t),",
      "\t\trequestMapper: (model) => ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}Request(",
      "\t\t\t\t// TODO: Add serialization fields",
      "\t\t\t\t),",
      "\t),",
      ");"
    ],
  },

  "Provider": {
    "prefix": "provider",
    "description": "Simple provider",
    "body": [
      "final $1Provider = Provider<$2>(",
      "  (ref) => $3,",
      ");"
    ]
  },

  "Provider with Family": {
    "prefix": "providerFamily",
    "description": "Simple provider with Family modifier",
    "body": [
      "final $1Provider = Provider.family<$2, $3>(",
      "  (ref, $4) => $5,",
      ");"
    ]
  },

  "BaseStateNotifier Provider": {
    "prefix": "baseStateNotifierProvider",
    "description": "BaseStateNotifier Provider",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}Provider =",
      "  BaseStateNotifierProvider<${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier, ${1:StateType}>(",
      "  (ref) => ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "    ref.watch(${2:}UseCaseProvider),",
      "    ref,",
      "  ),",
      ");"
    ]
  },

  "SimpleStateNotifier Provider": {
    "prefix": "simpleStateNotifierProvider",
    "description": "SimpleStateNotifier Provider",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}Provider =",
      "  StateNotifierProvider<${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier, ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}State>(",
      "  (ref) => ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "    ref.watch(${2:}UseCaseProvider),",
      "    ref,",
      "  ),",
      ");"
    ]
  },

  "Provider Listenable": {
    "prefix": "ref.listen",
    "description": "Provider Listenable",
    "body": [
      "ref.listen<$1>($2, (previous, next) {",
      "  $3",
      "});"
    ]
  },

  "BaseStateNotifier": {
    "prefix": "baseStateNotifier",
    "description": "BaseStateNotifier with a use case.",
    "body": [
      "import 'package:hooks_riverpod/hooks_riverpod.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier extends BaseStateNotifier<${1:}> {",
      "\tfinal ${2:}UseCase _${2/(.*)/${1:/camelcase}/}UseCase;",
      "\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "\t\tthis._${2/(.*)/${1:/camelcase}/}UseCase,",
      "\t\tsuper.ref,",
      "\t);",
      "\t// TODO: Add your methods and logic here",
      "}"
    ]
  },

  "SimpleStateNotifier": {
    "prefix": "simpleStateNotifier",
    "description": "SimpleStateNotifier with a use case.",
    "body": [
      "import 'package:hooks_riverpod/hooks_riverpod.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier extends SimpleStateNotifier<${1:}> {",
      "\tfinal ${2:}UseCase _${2/(.*)/${1:/camelcase}/}UseCase;",
      "\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "\t\tthis._${2/(.*)/${1:/camelcase}/}UseCase,",
      "\t\tRef ref,",
      "\t) : super(ref, const ${1:}.initial());",
      "\t// TODO: Add your methods and logic here",
      "}"
    ]
  },

  "HookWidget": {
    "prefix": "hookWidget",
    "description": "HookWidget",
    "body": [
      "import 'package:flutter/material.dart';",
      "import 'package:flutter_hooks/flutter_hooks.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/} extends HookWidget {",
      "\tconst ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}({super.key});",
      "\t@override",
      "\tWidget build(BuildContext context) {",
      "\t\treturn Container();",
      "\t}",
      "}"
    ]
  },

  "ResponseModel": {
    "prefix": "responseModel",
    "description": "Generic response model",
    "body": [
      "import 'package:json_annotation/json_annotation.dart';",
      "part '${TM_FILENAME/(.*)/${1:/downcase}/}_response.g.dart';",
      "@JsonSerializable()",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/}Response {",
      "\tfinal int id;",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}Response({required this.id});",
      "\tfactory ${TM_FILENAME/(.*)/${1:/pascalcase}/}Response.fromJson(Map<String, dynamic> json) =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}ResponseFromJson(json);",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/}Response { id: \\$id }';",
      "\t}",
      "}"
    ]
  },

  "RequestModel": {
    "prefix": "requestModel",
    "description": "Generic request model",
    "body": [
      "import 'package:json_annotation/json_annotation.dart';",
      "part '${TM_FILENAME/(.*)/${1:/downcase}/}_request.g.dart';",
      "@JsonSerializable()",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/}Request {",
      "\tfinal int id;",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}Request({required this.id});",
      "\tfactory ${TM_FILENAME/(.*)/${1:/pascalcase}/}Request.fromJson(Map<String, dynamic> json) =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}RequestFromJson(json);",
      "\tMap<String, dynamic> toJson() =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}RequestToJson(this);",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/}Request { id: \\$id }';",
      "\t}",
      "}"
    ]
  },

 "EntityModel": {
    "prefix": "entityModel",
    "description": "Generic entity",
    "body": [
      "import 'package:equatable/equatable.dart';",
      "",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/} extends Equatable {",
      "\tfinal int id;",
      "",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}(this.id);",
      "",
      "\t@override",
      "\tList<Object?> get props => [id];",
      "",
      "\t@override",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/} { id: \\$id }';",
      "\t}",
      "}"
    ]
  },
  
  "SvgAsset": {
    "prefix": "svg",
    "description": "SVG picture asset",
    "body": [
      "SvgPicture.asset(",
      "  ImageAssets.$1,",
      "),"
    ]
  }
}
```


# 📜 Code Snippets

To import these snippets in VS Code: 
  * Open the command palette(**Ctrl+Shift+P**) in Visual Studio Code.
  * Type **Snippets: Configure User Snippets** and select it from the options.
  * From the list of languages, select **'Dart'**.
  * In the **dart.json** file, simply copy paste the code below into Global Snippets File

```json
{
  "Text Theme": {
    "prefix": "tt",
    "description": "Text Theme",
    "body": "Theme.of(context).textTheme"
  },

  "Border Radius": {
    "prefix": "bradius",
    "description": "Border Radius",
    "body": ["const BorderRadius.all(Radius.circular(${1:radius}))"]
  },

  "Part statement": {
    "prefix": "ptg",
    "description": "Generated part statement",
    "body": ["part '${TM_FILENAME_BASE}.g.dart'"]
  },

  "Part 'Freezed' statement": {
    "prefix": "ptf",
    "description": "Freezed part statement",
    "body": ["part '${TM_FILENAME_BASE}.freezed.dart'"]
  },

  "Freezed Data Class": {
    "prefix": "fdataclass",
    "description": "Freezed Data Class",
    "body": [
      "import 'package:freezed_annotation/freezed_annotation.dart'",
      "",
      "part '${TM_FILENAME_BASE/(.*)/${1:/lowercase}/g}.freezed.dart'",
      "part '${TM_FILENAME_BASE/(.*)/${1:/lowercase}/g}.g.dart'",
      "@freezed",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} with _$${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} {",
      "\tconst ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}._()",
      "\tconst factory ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}(${2}) = _${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}",
      "}"
    ]
  },

  "Freezed Union": {
    "prefix": "funion",
    "description": "Freezed Union",
    "body": [
      "@freezed",
      "class ${1:Union} with _$${1:Union} {",
      "\tconst ${1:Union}._()",
      "\tconst factory ${1:Union}.${2}(${4}) = ${3}",
      "}"
    ]
  },

  "Freezed Union Case": {
    "prefix": "funioncase",
    "description": "Freezed Union Case",
    "body": ["const factory ${1:Union}.${2}(${4}) = ${3}"]
  },

  "Import mocks statement": {
    "prefix": "mocks",
    "description": "Mocks statement",
    "body": ["import '${TM_FILENAME_BASE}.mocks.dart'"]
  },

  "From JSON": {
    "prefix": "fromJson",
    "description": "From JSON",
    "body": ["factory ${1}.fromJson(Map<String, dynamic> json) => _$${1}FromJson(json)"]
  },

  "To JSON": {
    "prefix": "tojson",
    "description": "To JSON",
    "body": ["Map<String, dynamic> toJson() => _$${1}ToJson(this)"]
  },

  "Class with filename": {
    "prefix": "classfile",
    "description": "Class with filename",
    "body": ["class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g} {${1}}"]
  },

  "Factory Constructor with Fields": {
    "prefix": "factory",
    "description": "Factory Constructor",
    "body": [
      "factory ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}.${2:ConstructorName}({required ${3:FieldType} ${4:FieldName}, required ${5:FieldType} ${6:FieldName}}) =>",
      "\t\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/g}._(",
      "\t\t\t\t${4:FieldName}: ${4:FieldName}",
      "\t\t\t\t${6:FieldName}: ${6:FieldName}",
      "\t\t\t\t// Add other fields here",
      "\t\t)"
    ]
  },

  "Consumer Stateless Widget": {
    "prefix": "consumerWidget",
    "description": "ConsumerStatelessWidget",
    "body": [
      "class $1 extends ConsumerWidget {",
      "\tconst $1({super.key})",
      "\t@override",
      "\tWidget build(BuildContext context, WidgetRef ref) {",
      "\t\treturn Container()",
      "\t}",
      "}"
    ]
  },

  "Consumer Stateful Widget": {
    "prefix": "consumerStatefulWidget",
    "description": "ConsumerStatefulWidget",
    "body": [
      "class $1 extends ConsumerStatefulWidget {",
      "  const $1({super.key});",
      "  @override",
      "  ConsumerState<ConsumerStatefulWidget> createState() => _$1State();",
      "}",
      "class _$1State extends ConsumerState<$1> {",
      "  @override",
      "  Widget build(BuildContext context) {",
      "    return Container();",
      "  }",
      "}"
    ]
  },

  "Hook Consumer Stateless Widget": {
    "prefix": "hookConsumerWidget",
    "description": "HookConsumerWidget",
    "body": [
      "class $1 extends HookConsumerWidget {",
      "  const $1({super.key});",
      "  @override",
      "  Widget build(BuildContext context, WidgetRef ref) {",
      "    return Container();",
      "  }",
      "}"
    ]
  },

  "Generic Entity Mapper": {
    "prefix": "entitymapper",
    "description": "Generic Entity Mapper",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}EntityMapperProvider =",
      "\t\tProvider<EntityMapper<${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}, ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}Response>>(",
      "\t(ref) => (",
      "\t\tresponseMapper: (response) => ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}(",
      "\t\t\t\t// TODO: Add initialization fields",
      "\t\t\t\t),",
      "\t\trequestMapper: (model) => ${TM_FILENAME_BASE/([a-z0-9]+)_?/${1:/capitalize}/g}Request(",
      "\t\t\t\t// TODO: Add serialization fields",
      "\t\t\t\t),",
      "\t),",
      ");"
    ],
  },

  "Provider": {
    "prefix": "provider",
    "description": "Simple provider",
    "body": [
      "final $1Provider = Provider<$2>(",
      "  (ref) => $3,",
      ");"
    ]
  },

  "Provider with Family": {
    "prefix": "providerFamily",
    "description": "Simple provider with Family modifier",
    "body": [
      "final $1Provider = Provider.family<$2, $3>(",
      "  (ref, $4) => $5,",
      ");"
    ]
  },

  "BaseStateNotifier Provider": {
    "prefix": "baseStateNotifierProvider",
    "description": "BaseStateNotifier Provider",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}Provider =",
      "  BaseStateNotifierProvider<${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier, ${1:StateType}>(",
      "  (ref) => ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "    ref.watch(${2:}UseCaseProvider),",
      "    ref,",
      "  ),",
      ");"
    ]
  },

  "SimpleStateNotifier Provider": {
    "prefix": "simpleStateNotifierProvider",
    "description": "SimpleStateNotifier Provider",
    "body": [
      "final ${TM_FILENAME_BASE/(.*)/${1:/camelcase}/}Provider =",
      "  StateNotifierProvider<${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier, ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}State>(",
      "  (ref) => ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "    ref.watch(${2:}UseCaseProvider),",
      "    ref,",
      "  ),",
      ");"
    ]
  },

  "Provider Listenable": {
    "prefix": "ref.listen",
    "description": "Provider Listenable",
    "body": [
      "ref.listen<$1>($2, (previous, next) {",
      "  $3",
      "});"
    ]
  },

  "BaseStateNotifier": {
    "prefix": "baseStateNotifier",
    "description": "BaseStateNotifier with a use case.",
    "body": [
      "import 'package:hooks_riverpod/hooks_riverpod.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier extends BaseStateNotifier<${1:}> {",
      "\tfinal ${2:}UseCase _${2/(.*)/${1:/camelcase}/}UseCase;",
      "\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "\t\tthis._${2/(.*)/${1:/camelcase}/}UseCase,",
      "\t\tsuper.ref,",
      "\t);",
      "\t// TODO: Add your methods and logic here",
      "}"
    ]
  },

  "SimpleStateNotifier": {
    "prefix": "simpleStateNotifier",
    "description": "SimpleStateNotifier with a use case.",
    "body": [
      "import 'package:hooks_riverpod/hooks_riverpod.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier extends SimpleStateNotifier<${1:}> {",
      "\tfinal ${2:}UseCase _${2/(.*)/${1:/camelcase}/}UseCase;",
      "\t${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}Notifier(",
      "\t\tthis._${2/(.*)/${1:/camelcase}/}UseCase,",
      "\t\tRef ref,",
      "\t) : super(ref, const ${1:}.initial());",
      "\t// TODO: Add your methods and logic here",
      "}"
    ]
  },

  "HookWidget": {
    "prefix": "hookWidget",
    "description": "HookWidget",
    "body": [
      "import 'package:flutter/material.dart';",
      "import 'package:flutter_hooks/flutter_hooks.dart';",
      "class ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/} extends HookWidget {",
      "\tconst ${TM_FILENAME_BASE/(.*)/${1:/pascalcase}/}({super.key});",
      "\t@override",
      "\tWidget build(BuildContext context) {",
      "\t\treturn Container();",
      "\t}",
      "}"
    ]
  },

  "ResponseModel": {
    "prefix": "responseModel",
    "description": "Generic response model",
    "body": [
      "import 'package:json_annotation/json_annotation.dart';",
      "part '${TM_FILENAME/(.*)/${1:/downcase}/}_response.g.dart';",
      "@JsonSerializable()",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/}Response {",
      "\tfinal int id;",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}Response({required this.id});",
      "\tfactory ${TM_FILENAME/(.*)/${1:/pascalcase}/}Response.fromJson(Map<String, dynamic> json) =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}ResponseFromJson(json);",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/}Response { id: \\$id }';",
      "\t}",
      "}"
    ]
  },

  "RequestModel": {
    "prefix": "requestModel",
    "description": "Generic request model",
    "body": [
      "import 'package:json_annotation/json_annotation.dart';",
      "part '${TM_FILENAME/(.*)/${1:/downcase}/}_request.g.dart';",
      "@JsonSerializable()",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/}Request {",
      "\tfinal int id;",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}Request({required this.id});",
      "\tfactory ${TM_FILENAME/(.*)/${1:/pascalcase}/}Request.fromJson(Map<String, dynamic> json) =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}RequestFromJson(json);",
      "\tMap<String, dynamic> toJson() =>",
      "\t\t_\$${TM_FILENAME/(.*)/${1:/pascalcase}/}RequestToJson(this);",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/}Request { id: \\$id }';",
      "\t}",
      "}"
    ]
  },

 "EntityModel": {
    "prefix": "entityModel",
    "description": "Generic entity",
    "body": [
      "import 'package:equatable/equatable.dart';",
      "",
      "class ${TM_FILENAME/(.*)/${1:/pascalcase}/} extends Equatable {",
      "\tfinal int id;",
      "",
      "\t${TM_FILENAME/(.*)/${1:/pascalcase}/}(this.id);",
      "",
      "\t@override",
      "\tList<Object?> get props => [id];",
      "",
      "\t@override",
      "\tString toString() {",
      "\t\treturn '${TM_FILENAME/(.*)/${1:/pascalcase}/} { id: \\$id }';",
      "\t}",
      "}"
    ]
  },
  
  "SvgAsset": {
    "prefix": "svg",
    "description": "SVG picture asset",
    "body": [
      "SvgPicture.asset(",
      "  ImageAssets.$1,",
      "),"
    ]
  }
}
```

