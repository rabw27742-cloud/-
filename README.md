ahmed_altaee_store/
├── pubspec.yaml
└── lib/
    ├── main.dart
    ├── screens/
    │   ├── login_screen.dart
    │   ├── home_screen.dart
    │   ├── products_screen.dart
    │   ├── cart_screen.dart
    │   └── dashboard_screen.dart
    ├── services/
    │   ├── database_service.dart
    │   ├── media_service.dart
    │   └── cart_service.dart
    └── models/
        └── app_models.dart (اختياري ولكن مفيد)
        name: ahmed_altaee_store
description: متجر أحمد الطائي
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  hive_flutter: ^1.1.0
  firebase_core: ^2.24.2
  firebase_auth: ^4.16.0
  google_sign_in: ^6.1.5
  firebase_storage: ^11.2.5
  image_picker: ^1.0.4
  path_provider: ^2.1.0
  url_launcher: ^6.1.14
  intl: ^0.18.1

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0

flutter:
  uses-material-design: true
  assets:
    - assets/google.png # ضع صورة شعار جوجل هنا
    import 'package:flutter/material.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'screens/login_screen.dart';
import 'services/database_service.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await DBService.init();
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'أحمد الطائي',
      theme: ThemeData(
        primarySwatch: Colors.grey,
        scaffoldBackgroundColor: Colors.grey[300],
        fontFamily: 'Cairo',
      ),
      home: LoginScreen(),
    );
  }
}
import 'package:hive_flutter/hive_flutter.dart';

class DBService {
  static late Box productBox;
  static late Box orderBox;
  static late Box customerBox;

  static init() async {
    await Hive.initFlutter();
    productBox = await Hive.openBox('products');
    orderBox = await Hive.openBox('orders');
    customerBox = await Hive.openBox('customers');
  }

  static void addProduct(Map<String, dynamic> data) {
    String id = DateTime.now().millisecondsSinceEpoch.toString();
    productBox.put(id, {...data, 'id': id});
  }

  static void deleteProduct(String id) {
    productBox.delete(id);
  }

  static void addOrder(Map<String, dynamic> order) {
    String id = DateTime.now().millisecondsSinceEpoch.toString();
    orderBox.put(id, {...order, 'id': id, 'isSynced': false});

    // تحديث دين العميل
    if (order['debt'] > 0) {
      var old = customerBox.get(order['clientPhone']) ?? {'name': order['clientName'], 'phone': order['clientPhone'], 'debt': 0};
      old['debt'] = (old['debt'] as num) + order['debt'];
      customerBox.put(order['clientPhone'], old);
    }
  }

  static List getProducts() => productBox.values.toList();
  static List getOrders() => orderBox.values.toList();
  static List getCustomers() => customerBox.values.toList();
}
import 'dart:io';
import 'package:image_picker/image_picker.dart';
import 'package:path_provider/path_provider.dart';

class MediaService {
  static Future<String?> pickImage() async {
    try {
      final XFile? image = await ImagePicker().pickImage(source: ImageSource.gallery);
      if (image == null) return null;
      final dir = await getApplicationDocumentsDirectory();
      String localPath = '${dir.path}/${DateTime.now().millisecondsSinceEpoch}.jpg';
      await File(image.path).copy(localPath);
      return localPath;
    } catch (e) {
      return null;
    }
  }

  static Widget displayImage(String? path) {
    if (path == null) return Icon(Icons.image, size: 50, color: Colors.grey[600]);
    try {
      return Image.file(File(path), fit: BoxFit.cover, errorBuilder: (_, __, ___) => Icon(Icons.broken_image));
    } catch (e) {
      return Icon(Icons.image_not_supported);
    }
  }
}
import 'package:flutter/material.dart';

class CartService extends ChangeNotifier {
  List<Map<String, dynamic>> items = [];

  void addItem(Map<String, dynamic> product, int qty) {
    if (qty <= 0) return;
    int index = items.indexWhere((e) => e['id'] == product['id']);
    if (index != -1) {
      items[index]['qty'] += qty;
    } else {
      items.add({
        'id': product['id'],
        'name': product['name'],
        'price': product['price'],
        'qty': qty,
        'image': product['image'],
      });
    }
    notifyListeners();
  }

  void removeItem(String id) {
    items.removeWhere((e) => e['id'] == id);
    notifyListeners();
  }

  void clear() {
    items.clear();
    notifyListeners();
  }

  double get total => items.fold(0, (sum, i) => sum + (i['price'] * i['qty']));
  int get count => items.fold(0, (sum, i) => sum + i['qty']);
}
import 'package:flutter/material.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'home_screen.dart';

class LoginScreen extends StatefulWidget {
  @override
  _LoginScreenState createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final TextEditingController phoneController = TextEditingController();
  final auth = FirebaseAuth.instance;
  bool isLoading = false;

  @override
  void initState() {
    super.initState();
    autoLogin();
  }

  void autoLogin() async {
    var box = await Hive.openBox('settings');
    if (box.get('isLoggedIn') == true) {
      Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => HomeScreen()));
    }
  }

  void loginWithPhone() async {
    setState(() => isLoading = true);
    try {
      await auth.verifyPhoneNumber(
        phoneNumber: phoneController.text.trim(),
        verificationCompleted: (cred) async {
          await auth.signInWithCredential(cred);
          _saveAndNavigate();
        },
        verificationFailed: (e) => _showError(e.message ?? 'فشل'),
        codeSent: (vid, token) => _showOtpDialog(vid),
        codeAutoRetrievalTimeout: (vid) {},
      );
    } catch (e) {
      _showError(e.toString());
    }
  }

  void _showOtpDialog(String vid) {
    TextEditingController otp = TextEditingController();
    showDialog(context: context, barrierDismissible: false, builder: (_) => AlertDialog(
      title: Text('رمز التحقق'),
      content: TextField(controller: otp, keyboardType: TextInputType.number, autofocus: true),
      actions: [
        TextButton(onPressed: () async {
          try {
            var cred = PhoneAuthProvider.credential(verificationId: vid, smsCode: otp.text);
            await auth.signInWithCredential(cred);
            _saveAndNavigate();
            Navigator.pop(context);
          } catch (e) { _showError(e.toString()); }
        }, child: Text('تأكيد'))
      ],
    ));
  }

  void _saveAndNavigate() async {
    var box = await Hive.openBox('settings');
    await box.put('isLoggedIn', true);
    setState(() => isLoading = false);
    Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => HomeScreen()));
  }

  void _showError(String msg) {
    setState(() => isLoading = false);
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(msg), backgroundColor: Colors.red));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.grey[300],
      body: Padding(padding: EdgeInsets.all(24), child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
        Icon(Icons.storefront, size: 80, color: Colors.grey[800]),
        SizedBox(height: 20),
        Text('أحمد الطائي', style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold)),
        SizedBox(height: 40),
        TextField(controller: phoneController, decoration: InputDecoration(labelText: 'رقم الهاتف (مثل 077...)', border: OutlineInputBorder(), filled: true, fillColor: Colors.white)),
        SizedBox(height: 15),
        isLoading ? CircularProgressIndicator() : Column(children: [
          ElevatedButton(onPressed: loginWithPhone, style: ElevatedButton.styleFrom(backgroundColor: Colors.grey[800], minimumSize: Size(double.infinity, 50)),
              child: Text('دخول برقم الهاتف', style: TextStyle(color: Colors.white))),
          SizedBox(height: 10),
          // اختصار لجوجل (يمكنك تفعيله بعد إعداد Firebase)
          ElevatedButton(onPressed: () {}, style: ElevatedButton.styleFrom(backgroundColor: Colors.grey[800], minimumSize: Size(double.infinity, 50)),
              child: Text('دخول بجوجل (قريباً)', style: TextStyle(color: Colors.white))),
        ]),
      ]),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../services/cart_service.dart';
import 'products_screen.dart';
import 'cart_screen.dart';
import 'dashboard_screen.dart';

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int currentIndex = 0;
  final screens = [ProductsScreen(), CartScreen(), DashboardScreen()];

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => CartService(),
      child: Scaffold(
        bottomNavigationBar: BottomNavigationBar(
          currentIndex: currentIndex,
          onTap: (i) => setState(() => currentIndex = i),
          backgroundColor: Colors.grey[400],
          selectedItemColor: Colors.grey[900],
          unselectedItemColor: Colors.grey[600],
          items: [
            BottomNavigationBarItem(icon: Icon(Icons.store), label: 'المتجر'),
            BottomNavigationBarItem(icon: Icon(Icons.shopping_cart), label: 'السلة'),
            BottomNavigationBarItem(icon: Icon(Icons.dashboard), label: 'التحكم'),
          ],
        ),
        body: screens[currentIndex],
      ),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../services/database_service.dart';
import '../services/media_service.dart';
import '../services/cart_service.dart';

class ProductsScreen extends StatefulWidget {
  @override
  _ProductsScreenState createState() => _ProductsScreenState();
}

class _ProductsScreenState extends State<ProductsScreen> {
  List products = [];
  Map<String, int> quantities = {};

  @override
  void initState() {
    super.initState();
    load();
  }

  void load() => setState(() => products = DBService.getProducts());

  void addToCart(String id, int qty, BuildContext ctx) {
    if (qty <= 0) return;
    var prod = products.firstWhere((p) => p['id'] == id);
    Provider.of<CartService>(ctx, listen: false).addItem(prod, qty);
    setState(() => quantities[id] = 0);
    ScaffoldMessenger.of(ctx).showSnackBar(SnackBar(content: Text('تمت الإضافة للسلة'), backgroundColor: Colors.grey[800]));
  }

  void deleteProduct(String id) {
    showDialog(context: context, builder: (_) => AlertDialog(
      title: Text('حذف المنتج'),
      content: Text('اضغط تأكيد للحذف'),
      actions: [
        TextButton(onPressed: () { DBService.deleteProduct(id); load(); Navigator.pop(context); }, child: Text('تأكيد', style: TextStyle(color: Colors.red)))
      ],
    ));
  }

  void addNewProduct() {
    TextEditingController nameCtrl = TextEditingController();
    TextEditingController priceCtrl = TextEditingController();
    String? imagePath;

    showDialog(context: context, builder: (_) => AlertDialog(
      title: Text('إضافة منتج'),
      content: Column(mainAxisSize: MainAxisSize.min, children: [
        TextField(controller: nameCtrl, decoration: InputDecoration(labelText: 'اسم المنتج')),
        TextField(controller: priceCtrl, keyboardType: TextInputType.number, decoration: InputDecoration(labelText: 'السعر بالدينار')),
        SizedBox(height: 10),
        ElevatedButton(onPressed: () async {
          imagePath = await MediaService.pickImage();
          setState(() {});
        }, child: Text(imagePath == null ? 'اختر صورة' : 'تم اختيار الصورة')),
        SizedBox(height: 10),
        if (imagePath != null) Container(height: 80, child: MediaService.displayImage(imagePath)),
      ]),
      actions: [
        TextButton(onPressed: () {
          if (nameCtrl.text.isNotEmpty && priceCtrl.text.isNotEmpty) {
            DBService.addProduct({
              'name': nameCtrl.text,
              'price': double.parse(priceCtrl.text),
              'image': imagePath,
            });
            load();
            Navigator.pop(context);
          }
        }, child: Text('حفظ'))
      ],
    ));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('أحمد الطائي - المتجر'), backgroundColor: Colors.grey[300], elevation: 0),
      body: GridView.builder(
        padding: EdgeInsets.all(12),
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, childAspectRatio: 0.75),
        itemCount: products.length,
        itemBuilder: (ctx, i) {
          var p = products[i];
          if (quantities[p['id']] == null) quantities[p['id']] = 0;
          return GestureDetector(
            onLongPress: () => deleteProduct(p['id']),
            child: Card(
              color: Colors.grey[200],
              shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
              child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
                Container(height: 70, width: 70, child: MediaService.displayImage(p['image'])),
                SizedBox(height: 8),
                Text(p['name'], style: TextStyle(fontWeight: FontWeight.bold)),
                Text('${p['price']} IQD', style: TextStyle(color: Colors.grey[800])),
                Row(mainAxisAlignment: MainAxisAlignment.center, children: [
                  IconButton(onPressed: () => setState(() { if(quantities[p['id']]! > 0) quantities[p['id']] = quantities[p['id']]! - 1; }), icon: Icon(Icons.remove, size: 18)),
                  Text('${quantities[p['id']]}'),
                  IconButton(onPressed: () => setState(() => quantities[p['id']] = quantities[p['id']]! + 1), icon: Icon(Icons.add, size: 18)),
                ]),
                ElevatedButton(onPressed: () => addToCart(p['id'], quantities[p['id']]!, ctx),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.grey[800]),
                  child: Text('➕ للسلة', style: TextStyle(color: Colors.white))),
              ]),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(onPressed: addNewProduct, backgroundColor: Colors.grey[800], child: Icon(Icons.add, color: Colors.white)),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:url_launcher/url_launcher.dart';
import '../services/cart_service.dart';
import '../services/database_service.dart';

class CartScreen extends StatelessWidget {
  void sendOrder(BuildContext ctx, CartService cart, String clientName, String clientPhone, double debt) {
    if (cart.items.isEmpty) return;
    String msg = "🛒 طلب جديد لأحمد الطائي:\n";
    for (var i in cart.items) {
      msg += "- ${i['name']} × ${i['qty']} = ${i['price'] * i['qty']} IQD\n";
    }
    double total = cart.total;
    msg += "💵 الإجمالي: $total IQD\n";
    if (debt > 0) msg += "⚠️ دين: $debt IQD";

    // حفظ الطلب محلياً
    DBService.addOrder({
      'clientName': clientName,
      'clientPhone': clientPhone,
      'items': cart.items,
      'total': total,
      'debt': debt,
    });

    cart.clear();
    String url = "https://wa.me/9647779744086?text=${Uri.encodeComponent(msg)}";
    launch(url);
    Navigator.pop(ctx);
  }

  @override
  Widget build(BuildContext context) {
    var cart = Provider.of<CartService>(context);
    TextEditingController nameCtrl = TextEditingController();
    TextEditingController phoneCtrl = TextEditingController();
    TextEditingController debtCtrl = TextEditingController(text: '0');

    return Scaffold(
      appBar: AppBar(title: Text('السلة (${cart.count})'), backgroundColor: Colors.grey[300], elevation: 0),
      body: Column(children: [
        Expanded(child: ListView.builder(
          itemCount: cart.items.length,
          itemBuilder: (ctx, i) {
            var item = cart.items[i];
            return ListTile(
              title: Text(item['name']),
              subtitle: Text('×${item['qty']} = ${item['price'] * item['qty']} IQD'),
              trailing: IconButton(onPressed: () => cart.removeItem(item['id']), icon: Icon(Icons.delete, color: Colors.red)),
            );
          },
        )),
        Padding(padding: EdgeInsets.all(16), child: Column(children: [
          Text('الإجمالي: ${cart.total} IQD', style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold)),
          TextField(controller: nameCtrl, decoration: InputDecoration(labelText: 'اسم العميل')),
          TextField(controller: phoneCtrl, decoration: InputDecoration(labelText: 'رقم العميل')),
          TextField(controller: debtCtrl, keyboardType: TextInputType.number, decoration: InputDecoration(labelText: 'دين إضافي (اختياري)')),
          SizedBox(height: 10),
          ElevatedButton(onPressed: () {
            double debt = double.tryParse(debtCtrl.text) ?? 0;
            sendOrder(context, cart, nameCtrl.text, phoneCtrl.text, debt);
          }, style: ElevatedButton.styleFrom(backgroundColor: Colors.grey[800], minimumSize: Size(double.infinity, 50)),
          child: Text('إرسال للواتساب', style: TextStyle(color: Colors.white))),
        ])),
      ]),
    );
  }
}
import 'package:flutter/material.dart';
import 'package:hive_flutter/hive_flutter.dart';
import '../services/database_service.dart';

class DashboardScreen extends StatefulWidget {
  @override
  _DashboardScreenState createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  double totalSales = 0;
  double totalDebts = 0;
  int ordersCount = 0;
  List customers = [];

  @override
  void initState() {
    super.initState();
    load();
  }

  void load() {
    var orders = DBService.getOrders();
    var custs = DBService.getCustomers();
    setState(() {
      totalSales = orders.fold(0, (sum, o) => sum + (o['total'] ?? 0));
      totalDebts = custs.fold(0, (sum, c) => sum + ((c['debt'] ?? 0) as num));
      ordersCount = orders.length;
      customers = custs;
    });
  }

  void payDebt(String phone) {
    TextEditingController amount = TextEditingController();
    showDialog(context: context, builder: (_) => AlertDialog(
      title: Text('تسجيل دفعة'),
      content: TextField(controller: amount, keyboardType: TextInputType.number, decoration: InputDecoration(hintText: 'المبلغ المدفوع')),
      actions: [
        TextButton(onPressed: () {
          var old = DBService.customerBox.get(phone);
          if (old != null) {
            double newDebt = (old['debt'] ?? 0) - double.parse(amount.text);
            old['debt'] = newDebt < 0 ? 0 : newDebt;
            DBService.customerBox.put(phone, old);
            load();
            Navigator.pop(context);
          }
        }, child: Text('تأكيد'))
      ],
    ));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('لوحة التحكم'), backgroundColor: Colors.grey[300], elevation: 0),
      body: Padding(padding: EdgeInsets.all(12), child: Column(children: [
        Row(children: [
          _card('إجمالي المبيعات', '$totalSales IQD', Icons.money),
          _card('الديون الكلية', '$totalDebts IQD', Icons.warning),
        ]),
        Row(children: [
          _card('عدد الطلبات', '$ordersCount', Icons.receipt),
          _card('العملاء', '${customers.length}', Icons.people),
        ]),
        SizedBox(height: 20),
        Expanded(child: ListView.builder(
          itemCount: customers.length,
          itemBuilder: (ctx, i) {
            var c = customers[i];
            return Card(color: Colors.grey[200], child: ListTile(
              title: Text(c['name'] ?? 'عميل'),
              subtitle: Text(c['phone']),
              trailing: Column(mainAxisSize: MainAxisSize.min, children: [
                Text('دين: ${c['debt']} IQD', style: TextStyle(color: Colors.red)),
                TextButton(onPressed: () => payDebt(c['phone']), child: Text('دفع', style: TextStyle(color: Colors.grey[800])))
              ]),
            ));
          },
        )),
      ]),
    );
  }

  Widget _card(String label, String value, IconData icon) {
    return Expanded(child: Card(
      color: Colors.grey[400],
      child: Padding(padding: EdgeInsets.all(12), child: Column(children: [
        Icon(icon, color: Colors.grey[900]),
        Text(value, style: TextStyle(fontWeight: FontWeight.bold, fontSize: 18)),
        Text(label, style: TextStyle(fontSize: 12)),
      ])),
    ));
  }
}

