# assignment--2
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

void main() {
  runApp(const Assignment2App());
}

class AppTheme {
  static const Color _seedColor = Color(0xFF1565C0);
  static const String _fontFamily = 'Cairo';

  static ThemeData lightTheme() {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: _seedColor,
      brightness: Brightness.light,
    );

    final textTheme = ThemeData(brightness: Brightness.light).textTheme.apply(
          fontFamily: _fontFamily,
          bodyColor: colorScheme.onSurface,
          displayColor: colorScheme.onSurface,
        );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      textTheme: textTheme,
      appBarTheme: AppBarTheme(
        backgroundColor: colorScheme.primaryContainer,
        foregroundColor: colorScheme.onPrimaryContainer,
        centerTitle: true,
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: colorScheme.primary,
          foregroundColor: colorScheme.onPrimary,
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
      outlinedButtonTheme: OutlinedButtonThemeData(
        style: OutlinedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
    );
  }

  static ThemeData darkTheme() {
    final colorScheme = ColorScheme.fromSeed(
      seedColor: _seedColor,
      brightness: Brightness.dark,
    );

    final textTheme = ThemeData(brightness: Brightness.dark).textTheme.apply(
          fontFamily: _fontFamily,
          bodyColor: colorScheme.onSurface,
          displayColor: colorScheme.onSurface,
        );

    return ThemeData(
      useMaterial3: true,
      colorScheme: colorScheme,
      textTheme: textTheme,
      appBarTheme: AppBarTheme(
        backgroundColor: colorScheme.primaryContainer,
        foregroundColor: colorScheme.onPrimaryContainer,
        centerTitle: true,
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: colorScheme.primary,
          foregroundColor: colorScheme.onPrimary,
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
      outlinedButtonTheme: OutlinedButtonThemeData(
        style: OutlinedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 14),
        ),
      ),
    );
  }
}

class Assignment2App extends StatefulWidget {
  const Assignment2App({super.key});

  @override
  State<Assignment2App> createState() => _Assignment2AppState();
}

class _Assignment2AppState extends State<Assignment2App> {
  ThemeMode _themeMode = ThemeMode.system;

  void _toggleTheme(BuildContext context) {
    final isCurrentlyDark = Theme.of(context).brightness == Brightness.dark;
    setState(() {
      _themeMode = isCurrentlyDark ? ThemeMode.light : ThemeMode.dark;
    });
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Assignment 2',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.lightTheme(),
      darkTheme: AppTheme.darkTheme(),
      themeMode: _themeMode,
      home: Builder(
        builder: (context) {
          final isDark = Theme.of(context).brightness == Brightness.dark;
          return A1HomeScreen(
            isDark: isDark,
            onToggleTheme: () => _toggleTheme(context),
            onOpenRegistration: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (_) => RegistrationScreen(
                    isDark: isDark,
                    onToggleTheme: () => _toggleTheme(context),
                  ),
                ),
              );
            },
          );
        },
      ),
    );
  }
}

class A1HomeScreen extends StatelessWidget {
  final bool isDark;
  final VoidCallback onToggleTheme;
  final VoidCallback onOpenRegistration;

  const A1HomeScreen({
    super.key,
    required this.isDark,
    required this.onToggleTheme,
    required this.onOpenRegistration,
  });

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(
        title: const Text('الشاشة الرئيسية (A1)'),
        actions: [
          IconButton(
            tooltip: 'تبديل الثيم',
            onPressed: onToggleTheme,
            icon: Icon(isDark ? Icons.light_mode : Icons.dark_mode),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Card(
              color: colorScheme.surfaceContainerHighest,
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      'تطبيق A1 بعد التنسيق',
                      style: textTheme.headlineSmall?.copyWith(
                        color: colorScheme.onSurface,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    const SizedBox(height: 8),
                    Text(
                      'جميع الألوان والخطوط في هذه الشاشة مستمدة حصرياً من ColorScheme و TextTheme.',
                      style: textTheme.bodyMedium?.copyWith(
                        color: colorScheme.onSurfaceVariant,
                      ),
                    ),
                  ],
                ),
              ),
            ),
            const SizedBox(height: 16),
            Card(
              color: colorScheme.secondaryContainer,
              child: SwitchListTile(
                title: Text(
                  'تفعيل الوضع الداكن',
                  style: textTheme.titleMedium?.copyWith(
                    color: colorScheme.onSecondaryContainer,
                  ),
                ),
                subtitle: Text(
                  isDark ? 'الوضع الداكن نشط حالياً' : 'الوضع الفاتح نشط حالياً',
                  style: textTheme.bodySmall?.copyWith(
                    color: colorScheme.onSecondaryContainer,
                  ),
                ),
                value: isDark,
                onChanged: (_) => onToggleTheme(),
              ),
            ),
            const Spacer(),
            FilledButton.icon(
              onPressed: onOpenRegistration,
              icon: const Icon(Icons.app_registration),
              label: const Text('فتح شاشة التسجيل'),
            ),
          ],
        ),
      ),
    );
  }
}

class RegistrationEntry {
  final String fullName;
  final String email;
  final String ageOrPhone;
  final String major;
  final double experienceLevel;

  const RegistrationEntry({
    required this.fullName,
    required this.email,
    required this.ageOrPhone,
    required this.major,
    required this.experienceLevel,
  });
}

class RegistrationScreen extends StatefulWidget {
  final bool isDark;
  final VoidCallback onToggleTheme;

  const RegistrationScreen({
    super.key,
    required this.isDark,
    required this.onToggleTheme,
  });

  @override
  State<RegistrationScreen> createState() => _RegistrationScreenState();
}

class _RegistrationScreenState extends State<RegistrationScreen> {
  final _formKey = GlobalKey<FormState>();

  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  final _ageOrPhoneController = TextEditingController();

  String? _selectedMajor;
  bool _obscurePassword = true;
  bool _acceptedTerms = false;
  double _experienceLevel = 3;
  bool _hasFailedSubmit = false;

  String _savedName = '';
  String _savedEmail = '';
  String _savedAgeOrPhone = '';
  String _savedMajor = '';
  double _savedExperience = 3;

  final List<String> _majors = const [
    'علوم الحاسب',
    'هندسة البرمجيات',
    'الذكاء الاصطناعي',
    'الأمن السيبراني',
  ];

  final List<RegistrationEntry> _entries = [];

  @override
  void dispose() {
    _nameController.dispose();
    _emailController.dispose();
    _passwordController.dispose();
    _ageOrPhoneController.dispose();
    super.dispose();
  }

  String? _validateName(String? value) {
    final text = value?.trim() ?? '';
    if (text.isEmpty) return 'الاسم الكامل مطلوب';
    if (text.length < 3) return 'يجب أن يكون الاسم 3 أحرف على الأقل';
    return null;
  }

  String? _validateEmail(String? value) {
    final text = value?.trim() ?? '';
    if (text.isEmpty) return 'البريد الإلكتروني مطلوب';
    final pattern = RegExp(r'^[\w\.-]+@([\w-]+\.)+[\w-]{2,4}$');
    if (!pattern.hasMatch(text)) return 'صيغة البريد الإلكتروني غير صحيحة';
    return null;
  }

  String? _validatePassword(String? value) {
    final text = value ?? '';
    if (text.isEmpty) return 'كلمة المرور مطلوبة';
    if (text.length < 8) return 'كلمة المرور يجب أن تكون 8 أحرف على الأقل';
    return null;
  }

  String? _validateAgeOrPhone(String? value) {
    final text = value?.trim() ?? '';
    if (text.isEmpty) return 'العمر أو رقم الجوال مطلوب';
    if (!RegExp(r'^\d+$').hasMatch(text)) return 'يجب إدخال أرقام فقط';
    return null;
  }

  void _submitForm() {
    final form = _formKey.currentState!;
    if (!form.validate()) {
      setState(() {
        _hasFailedSubmit = true;
      });
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('يرجى تصحيح الأخطاء الظاهرة أسفل الحقول.'),
        ),
      );
      return;
    }

    form.save();
    _savedExperience = _experienceLevel;

    setState(() {
      _entries.insert(
        0,
        RegistrationEntry(
          fullName: _savedName,
          email: _savedEmail,
          ageOrPhone: _savedAgeOrPhone,
          major: _savedMajor,
          experienceLevel: _savedExperience,
        ),
      );
    });

    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(
        content: Text('تم حفظ بيانات التسجيل بنجاح!'),
      ),
    );

    showDialog<void>(
      context: context,
      builder: (dialogContext) {
        return AlertDialog(
          title: const Text('ملخص التسجيل'),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text('الاسم: $_savedName'),
              const SizedBox(height: 4),
              Text('البريد الإلكتروني: $_savedEmail'),
              const SizedBox(height: 4),
              Text('العمر / الهاتف: $_savedAgeOrPhone'),
              const SizedBox(height: 4),
              Text('التخصص: $_savedMajor'),
              const SizedBox(height: 4),
              Text('مستوى الخبرة: ${_savedExperience.round()} / 5'),
            ],
          ),
          actions: [
            FilledButton(
              onPressed: () => Navigator.pop(dialogContext),
              child: const Text('إغلاق'),
            ),
          ],
        );
      },
    );
  }

  void _resetForm() {
    _formKey.currentState?.reset();
    _nameController.clear();
    _emailController.clear();
    _passwordController.clear();
    _ageOrPhoneController.clear();

    setState(() {
      _selectedMajor = null;
      _obscurePassword = true;
      _acceptedTerms = false;
      _experienceLevel = 3;
      _hasFailedSubmit = false;
    });

    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('تم تفريغ النموذج.')),
    );
  }

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;
    final textTheme = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(
        title: const Text('نموذج التسجيل'),
        actions: [
          IconButton(
            tooltip: 'تبديل الثيم',
            onPressed: widget.onToggleTheme,
            icon: Icon(widget.isDark ? Icons.light_mode : Icons.dark_mode),
          ),
        ],
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          autovalidateMode: _hasFailedSubmit
              ? AutovalidateMode.onUserInteraction
              : AutovalidateMode.disabled,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Text(
                'بيانات المتقدم',
                style: textTheme.headlineSmall?.copyWith(
                  color: colorScheme.onSurface,
                  fontWeight: FontWeight.bold,
                ),
              ),
              const SizedBox(height: 4),
              Text(
                'ملاحظة: اضغط مطوّلاً على حقل الاسم الكامل لمسحه.',
                style: textTheme.bodySmall?.copyWith(
                  color: colorScheme.onSurfaceVariant,
                ),
              ),
              const SizedBox(height: 16),
              GestureDetector(
                onLongPress: () {
                  _nameController.clear();
                  ScaffoldMessenger.of(context).showSnackBar(
                    const SnackBar(content: Text('تم مسح حقل الاسم الكامل')),
                  );
                },
                child: TextFormField(
                  controller: _nameController,
                  decoration: const InputDecoration(
                    labelText: 'الاسم الكامل',
                    prefixIcon: Icon(Icons.person),
                    border: OutlineInputBorder(),
                  ),
                  validator: _validateName,
                  onSaved: (value) => _savedName = value!.trim(),
                ),
              ),
              const SizedBox(height: 14),
              TextFormField(
                controller: _emailController,
                keyboardType: TextInputType.emailAddress,
                decoration: const InputDecoration(
                  labelText: 'البريد الإلكتروني',
                  prefixIcon: Icon(Icons.email),
                  border: OutlineInputBorder(),
                ),
                validator: _validateEmail,
                onSaved: (value) => _savedEmail = value!.trim(),
              ),
              const SizedBox(height: 14),
              TextFormField(
                controller: _passwordController,
                obscureText: _obscurePassword,
                decoration: InputDecoration(
                  labelText: 'كلمة المرور',
                  prefixIcon: const Icon(Icons.lock),
                  border: const OutlineInputBorder(),
                  suffixIcon: IconButton(
                    tooltip: _obscurePassword ? 'إظهار' : 'إخفاء',
                    onPressed: () {
                      setState(() {
                        _obscurePassword = !_obscurePassword;
                      });
                    },
                    icon: Icon(
                      _obscurePassword ? Icons.visibility : Icons.visibility_off,
                    ),
                  ),
                ),
                validator: _validatePassword,
              ),
              const SizedBox(height: 14),
              TextFormField(
                controller: _ageOrPhoneController,
                keyboardType: TextInputType.number,
                inputFormatters: [FilteringTextInputFormatter.digitsOnly],
                decoration: const InputDecoration(
                  labelText: 'العمر أو رقم الهاتف',
                  prefixIcon: Icon(Icons.dialpad),
                  border: OutlineInputBorder(),
                ),
                validator: _validateAgeOrPhone,
                onSaved: (value) => _savedAgeOrPhone = value!.trim(),
              ),
              const SizedBox(height: 14),
              DropdownButtonFormField<String>(
                initialValue: _selectedMajor,
                decoration: const InputDecoration(
                  labelText: 'التخصص',
                  prefixIcon: Icon(Icons.school),
                  border: OutlineInputBorder(),
                ),
                items: _majors
                    .map(
                      (major) => DropdownMenuItem<String>(
                        value: major,
                        child: Text(major),
                      ),
                    )
                    .toList(),
                validator: (value) => (value == null || value.isEmpty)
                    ? 'يرجى اختيار التخصص'
                    : null,
                onChanged: (value) {
                  setState(() {
                    _selectedMajor = value;
                  });
                },
                onSaved: (value) => _savedMajor = value ?? '',
              ),
              const SizedBox(height: 16),
              Text(
                'مستوى الخبرة: ${_experienceLevel.round()} / 5',
                style: textTheme.titleSmall?.copyWith(
                  color: colorScheme.onSurface,
                ),
              ),
              Slider(
                value: _experienceLevel,
                min: 1,
                max: 5,
                divisions: 4,
                label: '${_experienceLevel.round()}',
                onChanged: (value) {
                  setState(() {
                    _experienceLevel = value;
                  });
                },
              ),
              const SizedBox(height: 8),
              FormField<bool>(
                initialValue: _acceptedTerms,
                validator: (value) =>
                    value == true ? null : 'يجب الموافقة على الشروط والأحكام',
                builder: (field) {
                  return Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      CheckboxListTile(
                        contentPadding: EdgeInsets.zero,
                        controlAffinity: ListTileControlAffinity.leading,
                        title: const Text('أوافق على الشروط والأحكام'),
                        value: _acceptedTerms,
                        onChanged: (checked) {
                          final val = checked ?? false;
                          setState(() {
                            _acceptedTerms = val;
                          });
                          field.didChange(val);
                        },
                      ),
                      if (field.hasError)
                        Padding(
                          padding: const EdgeInsets.only(right: 12),
                          child: Text(
                            field.errorText!,
                            style: textTheme.bodySmall?.copyWith(
                              color: colorScheme.error,
                            ),
                          ),
                        ),
                    ],
                  );
                },
              ),
              const SizedBox(height: 16),
              Row(
                children: [
                  Expanded(
                    child: FilledButton(
                      onPressed: _submitForm,
                      child: const Text('إرسال'),
                    ),
                  ),
                  const SizedBox(width: 12),
                  Expanded(
                    child: OutlinedButton(
                      onPressed: _resetForm,
                      child: const Text('إعادة تعيين'),
                    ),
                  ),
                ],
              ),
              if (_entries.isNotEmpty) ...[
                const SizedBox(height: 24),
                Text(
                  'التسجيلات السابقة (اسحب للحذف)',
                  style: textTheme.titleMedium?.copyWith(
                    color: colorScheme.onSurface,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const SizedBox(height: 8),
                ListView.builder(
                  shrinkWrap: true,
                  physics: const NeverScrollableScrollPhysics(),
                  itemCount: _entries.length,
                  itemBuilder: (context, index) {
                    final item = _entries[index];
                    return Dismissible(
                      key: ValueKey('${item.email}_$index'),
                      direction: DismissDirection.endToStart,
                      background: Container(
                        alignment: Alignment.centerLeft,
                        padding: const EdgeInsets.symmetric(horizontal: 20),
                        color: colorScheme.errorContainer,
                        child: Icon(
                          Icons.delete,
                          color: colorScheme.onErrorContainer,
                        ),
                      ),
                      onDismissed: (_) {
                        setState(() {
                          _entries.removeAt(index);
                        });
                        ScaffoldMessenger.of(context).showSnackBar(
                          SnackBar(content: Text('تم حذف ${item.fullName}')),
                        );
                      },
                      child: Card(
                        color: colorScheme.surfaceContainerLow,
                        child: ListTile(
                          title: Text(item.fullName),
                          subtitle: Text('${item.major} • ${item.email}'),
                          trailing: Text('${item.experienceLevel.round()}/5'),
                        ),
                      ),
                    );
                  },
                ),
              ],
            ],
          ),
        ),
      ),
    );
  }
}
