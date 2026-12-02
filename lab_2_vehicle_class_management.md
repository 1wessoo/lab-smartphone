**Name:** waseem gber  
**St Id:** 202230017  
**Course:** Smartphone Programming Lab  

# Lab 2: Task 1 + 2 + 3 + 4

## Code

```dart
class Vehicle {
  int? _year;
  String? _model;
  String? _color;

  Vehicle({int? year, String? model, String? color}) {
    _year = year ?? 2022;
    _model = model ?? "Unknown";
    _color = color ?? "Unpainted";
  }

  int get year => _year ?? 2022;
  set year(int? value) {
    _year = (value == null || value < 2020) ? 2020 : value;
  }

  String get model => _model ?? "Unknown";
  set model(String? value) {
    _model = value ?? "Unknown";
  }

  String get color => _color ?? "Unpainted";
  set color(String? value) {
    _color = value ?? "Unpainted";
  }

  void displayInfo() {
    print("$model ($year) - color: $color");
    if (isNewModel()) {
      print("This is a new model!");
    }
  }

  bool isNewModel() {
    int currentYear = DateTime.now().year;
    return (currentYear - year) <= 5;
  }
}

void main() {
  Vehicle vehicle1 = Vehicle(year: 2022, model: "Toyota Camry", color: "Blue");
  Vehicle vehicle2 = Vehicle(year: 2021, model: "Honda Civic", color: "Gray");
  Vehicle vehicle3 = Vehicle(year: 2023, model: "Ford Mustang", color: "Black");
  Vehicle vehicle4 = Vehicle(year: 2025, model: "Tesla Model 3", color: "White");

  List<Vehicle> vehicles = [vehicle1, vehicle2, vehicle3, vehicle4];

  vehicle4..color = "Red";
  vehicle1..year = 2025;

  print("All Vehicles:");
  for (var vehicle in vehicles) {
    vehicle.displayInfo();
  }

  print("\nOlder Vehicles:");
  int currentYear = DateTime.now().year;
  for (var vehicle in vehicles) {
    if (currentYear - vehicle.year > 3) {
      vehicle.displayInfo();
    }
  }
}
```

## Output

```text
All Vehicles:
Toyota Camry (2025) - color: Blue
This is a new model!
Honda Civic (2021) - color: Gray
This is a new model!
Ford Mustang (2023) - color: Black
This is a new model!
Tesla Model 3 (2025) - color: Red
This is a new model!

Older Vehicles:
Honda Civic (2021) - color: Gray
This is a new model!
```