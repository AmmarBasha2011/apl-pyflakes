# مكتبة pyflakes للغة APL

فحص أخطاء بايثون. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pyflakes`.

## التثبيت

```
عمار مكتبة تحميل pyflakes
```

أو من داخل مشروعك:

```apl
استورد pyflakes
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pyflakes`، فلازم تكون متسطبة:

```
pip install pyflakes
```

## الكلمات اللي بتضيفها

**246 عنصراً عربياً** (الدوال: 242، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `باي_فلاكس_ابي_تشيك` | `pyflakes.api.check` | دالة |
| `باي_فلاكس_ابي_تشيك_ريكورسيف` | `pyflakes.api.checkRecursive` | دالة |
| `باي_فلاكس_ابي_تشيك_مسار` | `pyflakes.api.checkPath` | دالة |
| `باي_فلاكس_ابي_تكرار_ساورك_كود` | `pyflakes.api.iterSourceCode` | دالة |
| `باي_فلاكس_ابي_مين` | `pyflakes.api.main` | دالة |
| `باي_فلاكس_ابي_هل_بيثون_ملف` | `pyflakes.api.isPythonFile` | دالة |
| `باي_فلاكس_تشيكير_ارجومينت` | `pyflakes.checker.Argument` | دالة |
| `باي_فلاكس_تشيكير_اسيجنمينت` | `pyflakes.checker.Assignment` | دالة |
| `باي_فلاكس_تشيكير_انوتاتيون` | `pyflakes.checker.Annotation` | دالة |
| `باي_فلاكس_تشيكير_انوتاتيون_حالة` | `pyflakes.checker.AnnotationState` | دالة |
| `باي_فلاكس_تشيكير_انوتاتيون_ريديفينيس` | `pyflakes.checker.Annotation.redefines` | دالة |
| `باي_فلاكس_تشيكير_بارس_بيرسينت_فورمات` | `pyflakes.checker.parse_percent_format` | دالة |
| `باي_فلاكس_تشيكير_بويلتين` | `pyflakes.checker.Builtin` | دالة |
| `باي_فلاكس_تشيكير_بيندينج` | `pyflakes.checker.Binding` | دالة |
| `باي_فلاكس_تشيكير_بيندينج_ريديفينيس` | `pyflakes.checker.Binding.redefines` | دالة |
| `باي_فلاكس_تشيكير_تشيكير` | `pyflakes.checker.Checker` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ADD` | `pyflakes.checker.Checker.ADD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_AND` | `pyflakes.checker.Checker.AND` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ARG` | `pyflakes.checker.Checker.ARG` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_AWAIT` | `pyflakes.checker.Checker.AWAIT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_BINOP` | `pyflakes.checker.Checker.BINOP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_BITOR` | `pyflakes.checker.Checker.BITOR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_BREAK` | `pyflakes.checker.Checker.BREAK` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_CALL` | `pyflakes.checker.Checker.CALL` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_DEL` | `pyflakes.checker.Checker.DEL` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_DICT` | `pyflakes.checker.Checker.DICT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_DIV` | `pyflakes.checker.Checker.DIV` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_EQ` | `pyflakes.checker.Checker.EQ` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_EXPR` | `pyflakes.checker.Checker.EXPR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_FOR` | `pyflakes.checker.Checker.FOR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_GT` | `pyflakes.checker.Checker.GT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_GTE` | `pyflakes.checker.Checker.GTE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_IF` | `pyflakes.checker.Checker.IF` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_IFEXP` | `pyflakes.checker.Checker.IFEXP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_IN` | `pyflakes.checker.Checker.IN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_INDEX` | `pyflakes.checker.Checker.INDEX` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_IS` | `pyflakes.checker.Checker.IS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ISNOT` | `pyflakes.checker.Checker.ISNOT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_LIST` | `pyflakes.checker.Checker.LIST` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_LOAD` | `pyflakes.checker.Checker.LOAD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_LT` | `pyflakes.checker.Checker.LT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_LTE` | `pyflakes.checker.Checker.LTE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_MATCH` | `pyflakes.checker.Checker.MATCH` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_MATCH_CASE` | `pyflakes.checker.Checker.MATCH_CASE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_MOD` | `pyflakes.checker.Checker.MOD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_MULT` | `pyflakes.checker.Checker.MULT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_NAME` | `pyflakes.checker.Checker.NAME` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_NOT` | `pyflakes.checker.Checker.NOT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_NOTEQ` | `pyflakes.checker.Checker.NOTEQ` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_NOTIN` | `pyflakes.checker.Checker.NOTIN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_OR` | `pyflakes.checker.Checker.OR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_PARAM` | `pyflakes.checker.Checker.PARAM` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_PASS` | `pyflakes.checker.Checker.PASS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_POW` | `pyflakes.checker.Checker.POW` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_RAISE` | `pyflakes.checker.Checker.RAISE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_SET` | `pyflakes.checker.Checker.SET` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_SLICE` | `pyflakes.checker.Checker.SLICE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_STORE` | `pyflakes.checker.Checker.STORE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_SUB` | `pyflakes.checker.Checker.SUB` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_TRY` | `pyflakes.checker.Checker.TRY` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_TUPLE` | `pyflakes.checker.Checker.TUPLE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_UADD` | `pyflakes.checker.Checker.UADD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_USUB` | `pyflakes.checker.Checker.USUB` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_WHILE` | `pyflakes.checker.Checker.WHILE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_WITH` | `pyflakes.checker.Checker.WITH` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_YIELD` | `pyflakes.checker.Checker.YIELD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_أضف_بيندينج` | `pyflakes.checker.Checker.addBinding` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اتريبوت` | `pyflakes.checker.Checker.ATTRIBUTE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_احذف` | `pyflakes.checker.Checker.DELETE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ارجومينتس` | `pyflakes.checker.Checker.ARGUMENTS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اسيجن` | `pyflakes.checker.Checker.ASSIGN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اسيرت` | `pyflakes.checker.Checker.ASSERT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اسينكفور` | `pyflakes.checker.Checker.ASYNCFOR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اسينكفونكتيونديف` | `pyflakes.checker.Checker.ASYNCFUNCTIONDEF` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اسينكويث` | `pyflakes.checker.Checker.ASYNCWITH` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اناسيجن` | `pyflakes.checker.Checker.ANNASSIGN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اوجاسيجن` | `pyflakes.checker.Checker.AUGASSIGN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اوجستور` | `pyflakes.checker.Checker.AUGSTORE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_اوجلود` | `pyflakes.checker.Checker.AUGLOAD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_بارامسبيك` | `pyflakes.checker.Checker.PARAMSPEC` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_بولوب` | `pyflakes.checker.Checker.BOOLOP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_بيتاند` | `pyflakes.checker.Checker.BITAND` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_بيتكسور` | `pyflakes.checker.Checker.BITXOR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تريستار` | `pyflakes.checker.Checker.TRYSTAR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تشيك_ديد_سكوبيس` | `pyflakes.checker.Checker.checkDeadScopes` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تيبيفار` | `pyflakes.checker.Checker.TYPEVAR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تيبيفارتوبل` | `pyflakes.checker.Checker.TYPEVARTUPLE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تيبيلياس` | `pyflakes.checker.Checker.TYPEALIAS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_تيمبلاتيستر` | `pyflakes.checker.Checker.TEMPLATESTR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جلب_بارينت` | `pyflakes.checker.Checker.getParent` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جلب_دوكسترينج` | `pyflakes.checker.Checker.getDocstring` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جلب_كومون_انسيستور` | `pyflakes.checker.Checker.getCommonAncestor` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جلب_نود_هاندلير` | `pyflakes.checker.Checker.getNodeHandler` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جلوبال` | `pyflakes.checker.Checker.GLOBAL` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جوينيدستر` | `pyflakes.checker.Checker.JOINEDSTR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_جينيراتوريكسب` | `pyflakes.checker.Checker.GENERATOREXP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ديسيندانت_من` | `pyflakes.checker.Checker.descendantOf` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ديفير_فونكتيون` | `pyflakes.checker.Checker.deferFunction` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ديفيرينت_فوركس` | `pyflakes.checker.Checker.differentForks` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ديكتكومب` | `pyflakes.checker.Checker.DICTCOMP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_رشيفت` | `pyflakes.checker.Checker.RSHIFT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ريبورت` | `pyflakes.checker.Checker.report` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ريتورن` | `pyflakes.checker.Checker.RETURN` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ستاريد` | `pyflakes.checker.Checker.STARRED` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_سوبسكريبت` | `pyflakes.checker.Checker.SUBSCRIPT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_سيتكومب` | `pyflakes.checker.Checker.SETCOMP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_فلورديف` | `pyflakes.checker.Checker.FLOORDIV` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_فورماتيدفالوي` | `pyflakes.checker.Checker.FORMATTEDVALUE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_فونكتيونديف` | `pyflakes.checker.Checker.FUNCTIONDEF` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كلاسديف` | `pyflakes.checker.Checker.CLASSDEF` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كومبار` | `pyflakes.checker.Checker.COMPARE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كومبريهينسيون` | `pyflakes.checker.Checker.COMPREHENSION` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كونتينوي` | `pyflakes.checker.Checker.CONTINUE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كونستانت` | `pyflakes.checker.Checker.CONSTANT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_كيورد` | `pyflakes.checker.Checker.KEYWORD` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_لامبدا` | `pyflakes.checker.Checker.LAMBDA` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_لشيفت` | `pyflakes.checker.Checker.LSHIFT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ليستكومب` | `pyflakes.checker.Checker.LISTCOMP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشاس` | `pyflakes.checker.Checker.MATCHAS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشستار` | `pyflakes.checker.Checker.MATCHSTAR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشسيكوينك` | `pyflakes.checker.Checker.MATCHSEQUENCE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشسينجليتون` | `pyflakes.checker.Checker.MATCHSINGLETON` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشفالوي` | `pyflakes.checker.Checker.MATCHVALUE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشكلاس` | `pyflakes.checker.Checker.MATCHCLASS` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشمابينج` | `pyflakes.checker.Checker.MATCHMAPPING` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتشور` | `pyflakes.checker.Checker.MATCHOR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ماتمولت` | `pyflakes.checker.Checker.MATMULT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ناميديكسبر` | `pyflakes.checker.Checker.NAMEDEXPR` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ناميكونستانت` | `pyflakes.checker.Checker.NAMECONSTANT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_نونلوكال` | `pyflakes.checker.Checker.NONLOCAL` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_انوتاتيون` | `pyflakes.checker.Checker.handleAnnotation` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_انوتاتيون_دائماً_ديفيريد` | `pyflakes.checker.Checker.handle_annotation_always_deferred` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_تشيلدرين` | `pyflakes.checker.Checker.handleChildren` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_دوكتيستس` | `pyflakes.checker.Checker.handleDoctests` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_نص_انوتاتيون` | `pyflakes.checker.Checker.handleStringAnnotation` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_نود` | `pyflakes.checker.Checker.handleNode` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_نود_احذف` | `pyflakes.checker.Checker.handleNodeDelete` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_نود_حمّل` | `pyflakes.checker.Checker.handleNodeLoad` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هاندل_نود_ستور` | `pyflakes.checker.Checker.handleNodeStore` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هل_دوكسترينج` | `pyflakes.checker.Checker.isDocstring` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_هل_ليتيرال_صف_ونباكينج` | `pyflakes.checker.Checker.isLiteralTupleUnpacking` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_وناريوب` | `pyflakes.checker.Checker.UNARYOP` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ويثيتيم` | `pyflakes.checker.Checker.WITHITEM` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يجنور` | `pyflakes.checker.Checker.ignore` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يكستسليك` | `pyflakes.checker.Checker.EXTSLICE` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يكسيبثاندلير` | `pyflakes.checker.Checker.EXCEPTHANDLER` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يلدفروم` | `pyflakes.checker.Checker.YIELDFROM` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يمبورت` | `pyflakes.checker.Checker.IMPORT` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_يمبورتفروم` | `pyflakes.checker.Checker.IMPORTFROM` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ين_سكوب` | `pyflakes.checker.Checker.in_scope` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ينتيربولاتيون` | `pyflakes.checker.Checker.INTERPOLATION` | دالة |
| `باي_فلاكس_تشيكير_تشيكير_ينفيرت` | `pyflakes.checker.Checker.INVERT` | دالة |
| `باي_فلاكس_تشيكير_تكرار_تشيلد_نوديس` | `pyflakes.checker.iter_child_nodes` | دالة |
| `باي_فلاكس_تشيكير_تكرار_قاموس_تشيلدرين` | `pyflakes.checker.iter_dict_children` | دالة |
| `باي_فلاكس_تشيكير_جلب_التيرناتيفيس` | `pyflakes.checker.getAlternatives` | دالة |
| `باي_فلاكس_تشيكير_جلب_نود_اسم` | `pyflakes.checker.getNodeName` | دالة |
| `باي_فلاكس_تشيكير_جينيراتور_سكوب` | `pyflakes.checker.GeneratorScope` | دالة |
| `باي_فلاكس_تشيكير_دوكتيست_سكوب` | `pyflakes.checker.DoctestScope` | دالة |
| `باي_فلاكس_تشيكير_ديتيكت_كلاس_سكوبيد_ماجيك` | `pyflakes.checker.DetectClassScopedMagic` | دالة |
| `باي_فلاكس_تشيكير_ديفينيتيون` | `pyflakes.checker.Definition` | دالة |
| `باي_فلاكس_تشيكير_ديفينيتيون_ريديفينيس` | `pyflakes.checker.Definition.redefines` | دالة |
| `باي_فلاكس_تشيكير_ستار_يمبورتاتيون` | `pyflakes.checker.StarImportation` | دالة |
| `باي_فلاكس_تشيكير_سكوب` | `pyflakes.checker.Scope` | دالة |
| `باي_فلاكس_تشيكير_سوبمودول_يمبورتاتيون` | `pyflakes.checker.SubmoduleImportation` | دالة |
| `باي_فلاكس_تشيكير_سوبمودول_يمبورتاتيون_ريديفينيس` | `pyflakes.checker.SubmoduleImportation.redefines` | دالة |
| `باي_فلاكس_تشيكير_فاريابل_مفتاح` | `pyflakes.checker.VariableKey` | دالة |
| `باي_فلاكس_تشيكير_فوتور_يمبورتاتيون` | `pyflakes.checker.FutureImportation` | دالة |
| `باي_فلاكس_تشيكير_فونكتيون_ديفينيتيون` | `pyflakes.checker.FunctionDefinition` | دالة |
| `باي_فلاكس_تشيكير_فونكتيون_سكوب` | `pyflakes.checker.FunctionScope` | دالة |
| `باي_فلاكس_تشيكير_فونكتيون_سكوب_ونوسيد_اسيجنمينتس` | `pyflakes.checker.FunctionScope.unused_assignments` | دالة |
| `باي_فلاكس_تشيكير_فونكتيون_سكوب_ونوسيد_انوتاتيونس` | `pyflakes.checker.FunctionScope.unused_annotations` | دالة |
| `باي_فلاكس_تشيكير_كلاس_ديفينيتيون` | `pyflakes.checker.ClassDefinition` | دالة |
| `باي_فلاكس_تشيكير_كلاس_سكوب` | `pyflakes.checker.ClassScope` | دالة |
| `باي_فلاكس_تشيكير_كومبريهينسيون_سكوب` | `pyflakes.checker.ComprehensionScope` | دالة |
| `باي_فلاكس_تشيكير_كونفيرت_إلى_قيمة` | `pyflakes.checker.convert_to_value` | دالة |
| `باي_فلاكس_تشيكير_مودول_سكوب` | `pyflakes.checker.ModuleScope` | دالة |
| `باي_فلاكس_تشيكير_ناميد_يكسبر_اسيجنمينت` | `pyflakes.checker.NamedExprAssignment` | دالة |
| `باي_فلاكس_تشيكير_نوع_سكوب` | `pyflakes.checker.TypeScope` | دالة |
| `باي_فلاكس_تشيكير_هل_تيبينج_وفيرلود` | `pyflakes.checker.is_typing_overload` | دالة |
| `باي_فلاكس_تشيكير_هل_نوتيمبليمينتيد_اسم_نود` | `pyflakes.checker.is_notimplemented_name_node` | دالة |
| `باي_فلاكس_تشيكير_ونهاندليد_مفتاح_نوع` | `pyflakes.checker.UnhandledKeyType` | دالة |
| `باي_فلاكس_تشيكير_يكسبورت_بيندينج` | `pyflakes.checker.ExportBinding` | دالة |
| `باي_فلاكس_تشيكير_يمبورتاتيون` | `pyflakes.checker.Importation` | دالة |
| `باي_فلاكس_تشيكير_يمبورتاتيون_ريديفينيس` | `pyflakes.checker.Importation.redefines` | دالة |
| `باي_فلاكس_تشيكير_يمبورتاتيون_فروم` | `pyflakes.checker.ImportationFrom` | دالة |
| `باي_فلاكس_تشيكير_ين_انوتاتيون` | `pyflakes.checker.in_annotation` | دالة |
| `باي_فلاكس_تشيكير_ين_نص_انوتاتيون` | `pyflakes.checker.in_string_annotation` | دالة |
| `باي_فلاكس_ريبورتير_ريبورتير` | `pyflakes.reporter.Reporter` | دالة |
| `باي_فلاكس_ريبورتير_ريبورتير_سينتاكس_خطأ` | `pyflakes.reporter.Reporter.syntaxError` | دالة |
| `باي_فلاكس_ريبورتير_ريبورتير_فلاك` | `pyflakes.reporter.Reporter.flake` | دالة |
| `باي_فلاكس_ريبورتير_ريبورتير_ونيكسبيكتيد_خطأ` | `pyflakes.reporter.Reporter.unexpectedError` | دالة |
| `باي_فلاكس_ميساجيس_F_نص_ميسينج_بلاسيهولديرس` | `pyflakes.messages.FStringMissingPlaceholders` | دالة |
| `باي_فلاكس_ميساجيس_T_نص_ميسينج_بلاسيهولديرس` | `pyflakes.messages.TStringMissingPlaceholders` | دالة |
| `باي_فلاكس_ميساجيس_اسيرت_صف` | `pyflakes.messages.AssertTuple` | دالة |
| `باي_فلاكس_ميساجيس_افتراضي_يكسيبت_نوت_آخر` | `pyflakes.messages.DefaultExceptNotLast` | دالة |
| `باي_فلاكس_ميساجيس_بريك_اوتسيد_لوب` | `pyflakes.messages.BreakOutsideLoop` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_بوسيتيونال_عدد_ميسماتش` | `pyflakes.messages.PercentFormatPositionalCountMismatch` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_ستار_ريكويريس_تسلسل` | `pyflakes.messages.PercentFormatStarRequiresSequence` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_ميسينج_ارجومينت` | `pyflakes.messages.PercentFormatMissingArgument` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_ميكسيد_بوسيتيونال_اند_ناميد` | `pyflakes.messages.PercentFormatMixedPositionalAndNamed` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_ونسوبورتيد_فورمات_تشاراكتير` | `pyflakes.messages.PercentFormatUnsupportedFormatCharacter` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_يكسبيكتيد_تسلسل` | `pyflakes.messages.PercentFormatExpectedSequence` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_يكسبيكتيد_مابينج` | `pyflakes.messages.PercentFormatExpectedMapping` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_يكسترا_ناميد_ارجومينتس` | `pyflakes.messages.PercentFormatExtraNamedArguments` | دالة |
| `باي_فلاكس_ميساجيس_بيرسينت_فورمات_ينفاليد_فورمات` | `pyflakes.messages.PercentFormatInvalidFormat` | دالة |
| `باي_فلاكس_ميساجيس_تو_ستاريد_يكسبريسيونس` | `pyflakes.messages.TwoStarredExpressions` | دالة |
| `باي_فلاكس_ميساجيس_تو_كثير_يكسبريسيونس_ين_ستاريد_اسيجنمينت` | `pyflakes.messages.TooManyExpressionsInStarredAssignment` | دالة |
| `باي_فلاكس_ميساجيس_دوبليكات_ارجومينت` | `pyflakes.messages.DuplicateArgument` | دالة |
| `باي_فلاكس_ميساجيس_دوكتيست_سينتاكس_خطأ` | `pyflakes.messages.DoctestSyntaxError` | دالة |
| `باي_فلاكس_ميساجيس_ريتورن_اوتسيد_فونكتيون` | `pyflakes.messages.ReturnOutsideFunction` | دالة |
| `باي_فلاكس_ميساجيس_ريديفينيد_وهيل_ونوسيد` | `pyflakes.messages.RedefinedWhileUnused` | دالة |
| `باي_فلاكس_ميساجيس_ريس_نوت_يمبليمينتيد` | `pyflakes.messages.RaiseNotImplemented` | دالة |
| `باي_فلاكس_ميساجيس_فوتور_فيتور_نوت_ديفينيد` | `pyflakes.messages.FutureFeatureNotDefined` | دالة |
| `باي_فلاكس_ميساجيس_فوروارد_انوتاتيون_سينتاكس_خطأ` | `pyflakes.messages.ForwardAnnotationSyntaxError` | دالة |
| `باي_فلاكس_ميساجيس_كسول_يمبورت_ستار_نوت_بيرميتيد` | `pyflakes.messages.LazyImportStarNotPermitted` | دالة |
| `باي_فلاكس_ميساجيس_كسول_يمبورت_نوت_عند_مودول_سكوب` | `pyflakes.messages.LazyImportNotAtModuleScope` | دالة |
| `باي_فلاكس_ميساجيس_كونتينوي_اوتسيد_لوب` | `pyflakes.messages.ContinueOutsideLoop` | دالة |
| `باي_فلاكس_ميساجيس_لات_فوتور_يمبورت` | `pyflakes.messages.LateFutureImport` | دالة |
| `باي_فلاكس_ميساجيس_مولتي_قيمة_ريبيتيد_مفتاح_فاريابل` | `pyflakes.messages.MultiValueRepeatedKeyVariable` | دالة |
| `باي_فلاكس_ميساجيس_مولتي_قيمة_ريبيتيد_مفتاح_ليتيرال` | `pyflakes.messages.MultiValueRepeatedKeyLiteral` | دالة |
| `باي_فلاكس_ميساجيس_ميساج` | `pyflakes.messages.Message` | دالة |
| `باي_فلاكس_ميساجيس_نص_دوت_فورمات_ميسينج_ارجومينت` | `pyflakes.messages.StringDotFormatMissingArgument` | دالة |
| `باي_فلاكس_ميساجيس_نص_دوت_فورمات_ميكسينج_اوتوماتيك` | `pyflakes.messages.StringDotFormatMixingAutomatic` | دالة |
| `باي_فلاكس_ميساجيس_نص_دوت_فورمات_يكسترا_بوسيتيونال_ارجومينتس` | `pyflakes.messages.StringDotFormatExtraPositionalArguments` | دالة |
| `باي_فلاكس_ميساجيس_نص_دوت_فورمات_يكسترا_ناميد_ارجومينتس` | `pyflakes.messages.StringDotFormatExtraNamedArguments` | دالة |
| `باي_فلاكس_ميساجيس_نص_دوت_فورمات_ينفاليد_فورمات` | `pyflakes.messages.StringDotFormatInvalidFormat` | دالة |
| `باي_فلاكس_ميساجيس_هل_ليتيرال` | `pyflakes.messages.IsLiteral` | دالة |
| `باي_فلاكس_ميساجيس_ونديفينيد_اسم` | `pyflakes.messages.UndefinedName` | دالة |
| `باي_فلاكس_ميساجيس_ونديفينيد_لوكال` | `pyflakes.messages.UndefinedLocal` | دالة |
| `باي_فلاكس_ميساجيس_ونديفينيد_يكسبورت` | `pyflakes.messages.UndefinedExport` | دالة |
| `باي_فلاكس_ميساجيس_ونوسيد_انوتاتيون` | `pyflakes.messages.UnusedAnnotation` | دالة |
| `باي_فلاكس_ميساجيس_ونوسيد_فاريابل` | `pyflakes.messages.UnusedVariable` | دالة |
| `باي_فلاكس_ميساجيس_ونوسيد_يمبورت` | `pyflakes.messages.UnusedImport` | دالة |
| `باي_فلاكس_ميساجيس_ونوسيد_ينديريكت_اسيجنمينت` | `pyflakes.messages.UnusedIndirectAssignment` | دالة |
| `باي_فلاكس_ميساجيس_يجير_وس_من_كسول_يمبورت` | `pyflakes.messages.EagerUseOfLazyImport` | دالة |
| `باي_فلاكس_ميساجيس_يف_صف` | `pyflakes.messages.IfTuple` | دالة |
| `باي_فلاكس_ميساجيس_يلد_اوتسيد_فونكتيون` | `pyflakes.messages.YieldOutsideFunction` | دالة |
| `باي_فلاكس_ميساجيس_يمبورت_ستار_نوت_بيرميتيد` | `pyflakes.messages.ImportStarNotPermitted` | دالة |
| `باي_فلاكس_ميساجيس_يمبورت_ستار_وساج` | `pyflakes.messages.ImportStarUsage` | دالة |
| `باي_فلاكس_ميساجيس_يمبورت_ستار_وسيد` | `pyflakes.messages.ImportStarUsed` | دالة |
| `باي_فلاكس_ميساجيس_يمبورت_شادويد_حسب_لوب_فار` | `pyflakes.messages.ImportShadowedByLoopVar` | دالة |
| `باي_فلاكس_ميساجيس_ينفاليد_برينت_سينتاكس` | `pyflakes.messages.InvalidPrintSyntax` | دالة |
| `باي_فلاكس_تشيكير_PYPY` | `pyflakes.checker.PYPY` | ثابت |
| `باي_فلاكس_تشيكير_انوتاتيون_حالة_BARE` | `pyflakes.checker.AnnotationState.BARE` | ثابت |
| `باي_فلاكس_تشيكير_انوتاتيون_حالة_NONE` | `pyflakes.checker.AnnotationState.NONE` | ثابت |
| `باي_فلاكس_تشيكير_انوتاتيون_حالة_نص` | `pyflakes.checker.AnnotationState.STRING` | ثابت |
