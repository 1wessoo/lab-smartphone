**Name:** waseem gber  
**St Id:** 202230017  
**Course:** Smartphone Programming Lab  

# Lab 1: Product Inventory Manager

---

## Task 1 - Data Setup

### Code
```dart
void main() {
  const List<String> products = ['Milk', 'Bread', 'Eggs', 'Cheese', 'Butter', 'Yogurt'];
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  print('Product Names:');
  print(products);
  print('Product Prices:');
  print(prices);
  print('Stock Quantities:');
  print(stock);
}
```

### Output
```text
Product Names:
[Milk, Bread, Eggs, Cheese, Butter, Yogurt]
Product Prices:
[1.25, 0.9, 2.5, 3.75, 2.2, 1.1]
Stock Quantities:
[20, 50, 30, 10, 15, 40]
```

---

## Task 2 - Price Category Function

### Code
```dart
void main() {
  print(priceCategory(3.75));
  print(priceCategory(2.50));
  print(priceCategory(1.25));
}

String priceCategory(double price) {
  if (price >= 3.0) {
    return 'Expensive';
  } else if (price >= 1.5) {
    return 'Moderate';
  } else {
    return 'Cheap';
  }
}
```

### Output
```text
Expensive
Moderate
Cheap
```

---

## Task 3 - Print Product List

### Code
```dart
void main() {
  const List<String> products = ['Milk', 'Bread', 'Eggs', 'Cheese', 'Butter', 'Yogurt'];
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  for (int i = 0; i < products.length; i++) {
    String category;
    if (prices[i] >= 3.0) {
      category = 'Expensive';
    } else if (prices[i] >= 1.5) {
      category = 'Moderate';
    } else {
      category = 'Cheap';
    }
    print('${i + 1}) ${products[i]} — \$${prices[i].toStringAsFixed(2)} — stock: ${stock[i]} — category: $category');
  }
}
```

### Output
```text
1) Milk — $1.25 — stock: 20 — category: Cheap
2) Bread — $0.90 — stock: 50 — category: Cheap
3) Eggs — $2.50 — stock: 30 — category: Moderate
4) Cheese — $3.75 — stock: 10 — category: Expensive
5) Butter — $2.20 — stock: 15 — category: Moderate
6) Yogurt — $1.10 — stock: 40 — category: Cheap
```

---

## Task 4 - Total Inventory Value

### Code
```dart
void main() {
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  double total = 0;
  for (int i = 0; i < prices.length; i++) {
    total += prices[i] * stock[i];
  }
  
  print('Total Inventory Value: \$${total.toStringAsFixed(2)}');
  
  if (total >= 200) {
    print('High value inventory');
  } else if (total >= 100) {
    print('Medium value inventory');
  } else {
    print('Low value inventory');
  }
}
```

### Output
```text
Total Inventory Value: $259.50
High value inventory
```

---

## Task 5 - Sort Products by Total Value

### Code
```dart
void main() {
  const List<String> products = ['Milk', 'Bread', 'Eggs', 'Cheese', 'Butter', 'Yogurt'];
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  List<String> sortedProducts = List.from(products);
  List<double> sortedPrices = List.from(prices);
  List<int> sortedStock = List.from(stock);
  
  for (int i = 0; i < sortedProducts.length; i++) {
    for (int j = i + 1; j < sortedProducts.length; j++) {
      if (sortedPrices[i] * sortedStock[i] < sortedPrices[j] * sortedStock[j]) {
        String tempProduct = sortedProducts[i];
        sortedProducts[i] = sortedProducts[j];
        sortedProducts[j] = tempProduct;
        
        double tempPrice = sortedPrices[i];
        sortedPrices[i] = sortedPrices[j];
        sortedPrices[j] = tempPrice;
        
        int tempStock = sortedStock[i];
        sortedStock[i] = sortedStock[j];
        sortedStock[j] = tempStock;
      }
    }
  }
  
  for (int i = 0; i < sortedProducts.length; i++) {
    String category;
    if (sortedPrices[i] >= 3.0) {
      category = 'Expensive';
    } else if (sortedPrices[i] >= 1.5) {
      category = 'Moderate';
    } else {
      category = 'Cheap';
    }
    print('${i + 1}) ${sortedProducts[i]} — \$${sortedPrices[i].toStringAsFixed(2)} — stock: ${sortedStock[i]} — category: $category');
  }
}
```

### Output
```text
1) Eggs — $2.50 — stock: 30 — category: Moderate
2) Bread — $0.90 — stock: 50 — category: Cheap
3) Yogurt — $1.10 — stock: 40 — category: Cheap
4) Cheese — $3.75 — stock: 10 — category: Expensive
5) Butter — $2.20 — stock: 15 — category: Moderate
6) Milk — $1.25 — stock: 20 — category: Cheap
```

---

## Task 6 - Highest/Lowest & Category Count

### Code
```dart
void main() {
  const List<String> products = ['Milk', 'Bread', 'Eggs', 'Cheese', 'Butter', 'Yogurt'];
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  int highestIdx = 0;
  int lowestIdx = 0;
  double highestVal = prices[0] * stock[0];
  double lowestVal = prices[0] * stock[0];
  
  int expensiveCount = 0;
  int moderateCount = 0;
  int cheapCount = 0;
  
  for (int i = 0; i < products.length; i++) {
    double itemTotal = prices[i] * stock[i];
    
    if (itemTotal > highestVal) {
      highestVal = itemTotal;
      highestIdx = i;
    }
    if (itemTotal < lowestVal) {
      lowestVal = itemTotal;
      lowestIdx = i;
    }
    
    if (prices[i] >= 3.0) {
      expensiveCount++;
    } else if (prices[i] >= 1.5) {
      moderateCount++;
    } else {
      cheapCount++;
    }
  }
  
  print('Highest Product: ${products[highestIdx]} (\$${highestVal.toStringAsFixed(2)})');
  print('Lowest Product: ${products[lowestIdx]} (\$${lowestVal.toStringAsFixed(2)})');
  print('{Expensive: $expensiveCount, Moderate: $moderateCount, Cheap: $cheapCount}');
}
```

### Output
```text
Highest Product: Eggs ($75.00)
Lowest Product: Milk ($25.00)
{Expensive: 1, Moderate: 2, Cheap: 3}
```

---

## Task 7 - Named Parameter Summary Function

### Code
```dart
void main() {
  const List<String> products = ['Milk', 'Bread', 'Eggs', 'Cheese', 'Butter', 'Yogurt'];
  const List<double> prices = [1.25, 0.90, 2.50, 3.75, 2.20, 1.10];
  const List<int> stock = [20, 50, 30, 10, 15, 40];
  
  printSummary(products: products, prices: prices, stock: stock);
}

void printSummary({required List products, required List prices, required List stock}) {
  int totalProducts = products.length;
  double totalVal = 0;
  int highestIdx = 0;
  int lowestIdx = 0;
  double highestVal = prices[0] * stock[0];
  double lowestVal = prices[0] * stock[0];
  
  for (int i = 0; i < products.length; i++) {
    double itemTotal = prices[i] * stock[i];
    totalVal += itemTotal;
    
    if (itemTotal > highestVal) {
      highestVal = itemTotal;
      highestIdx = i;
    }
    if (itemTotal < lowestVal) {
      lowestVal = itemTotal;
      lowestIdx = i;
    }
  }
  
  print('Total number of products: $totalProducts');
  print('Total inventory value: \$${totalVal.toStringAsFixed(2)}');
  print('Highest value product: ${products[highestIdx]}');
  print('Lowest value product: ${products[lowestIdx]}');
}
```

### Output
```text
Total number of products: 6
Total inventory value: $259.50
Highest value product: Eggs
Lowest value product: Milk
```