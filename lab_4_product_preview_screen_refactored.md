**Name:** waseem gber

**St Id:** 202230017

**Course:** Smartphone Programming Lab

# Lab 4

## Code

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Product Preview Lab',
      home: ProductScreen(),
    );
  }
}

class ProductScreen extends StatelessWidget {
  const ProductScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Product Preview'),
        backgroundColor: Colors.blue,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Center(
          child: Card(
            elevation: 4,
            shape: RoundedRectangleBorder(
              borderRadius: BorderRadius.circular(12),
            ),
            child: Padding(
              padding: const EdgeInsets.all(16.0),
              child: Row(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  SizedBox(
                    width: 120,
                    height: 180,
                    child: Image.network(
                      'https://images.unsplash.com/photo-1546435770-a3e426bf472b?w=500&auto=format&fit=crop&q=60',
                      fit: BoxFit.cover,
                    ),
                  ),
                  const SizedBox(width: 16),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      mainAxisSize: MainAxisSize.min,
                      children: [
                        const Text(
                          "AudioBliss Pro Headphones",
                          style: TextStyle(
                            fontSize: 18,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        const SizedBox(height: 8),
                        Row(
                          children: List.generate(
                            5,
                            (index) => const Icon(
                              Icons.star,
                              color: Colors.amber,
                              size: 18,
                            ),
                          ),
                        ),
                        const SizedBox(height: 12),
                        const FeatureRow(
                          icon: Icons.bluetooth,
                          text: "Wireless Connectivity",
                        ),
                        const SizedBox(height: 6),
                        const FeatureRow(
                          icon: Icons.access_time,
                          text: "50-Hour Microphone",
                        ),
                        const SizedBox(height: 6),
                        const FeatureRow(
                          icon: Icons.volume_up,
                          text: "Spatial Audio",
                        ),
                        const SizedBox(height: 6),
                        const FeatureRow(
                          icon: Icons.mic,
                          text: "Active Noise Cancellation",
                        ),
                        const SizedBox(height: 12),
                        const Text(
                          "\$199.99",
                          style: TextStyle(
                            fontSize: 20,
                            fontWeight: FontWeight.bold,
                            color: Colors.green,
                          ),
                        ),
                        const SizedBox(height: 16),
                        Container(
                          padding: const EdgeInsets.symmetric(
                            vertical: 12,
                            horizontal: 20,
                          ),
                          decoration: BoxDecoration(
                            color: Colors.green,
                            borderRadius: BorderRadius.circular(8.0),
                          ),
                          child: const Center(
                            child: Text(
                              "Add to Cart",
                              style: TextStyle(
                                color: Colors.white,
                                fontWeight: FontWeight.bold,
                                fontSize: 16,
                              ),
                            ),
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}

class FeatureRow extends StatelessWidget {
  const FeatureRow({super.key, required this.icon, required this.text});

  final IconData icon;
  final String text;

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Icon(icon, size: 16, color: Colors.grey[700]),
        const SizedBox(width: 8),
        Expanded(
          child: Text(
            text,
            style: const TextStyle(fontSize: 13, color: Colors.black87),
          ),
        ),
      ],
    );
  }
}
```

## Output Preview

- **App Title:** Product Preview Lab
- **AppBar:** Product Preview (Blue background)
- **Product Card:**
  - **Image:** Headphones image loaded from Unsplash (`120x180`)
  - **Title:** AudioBliss Pro Headphones
  - **Rating:** 5 Amber Stars (`★★★★★`)
  - **Features:**
    - Wireless Connectivity
    - 50-Hour Microphone
    - Spatial Audio
    - Active Noise Cancellation
  - **Price:** `$199.99` (Bold Green)
  - **Action Button:** Add to Cart (Green container with white bold text)