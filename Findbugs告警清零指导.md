类型1：DM_DEFAULT_ENCODING（文件操作句柄，使用时没有制定默认编码格式）

解决办法：使用可以制定默认编码格式的方法，并添加默认编码格式

类型2：DM_CONVERT_CASE 使用平台默认的编码格式对字符串进行大小写转换，这可能导致国际字符的转换不当。

解决方法：String.toUpperCase(Locale.US) \ String.toLowerCase(Locale.US)

类型3：BC_UNCONFIRMED_CAST 强制进行类型转换，但是输入参数类型不一定符合。

解决办法：强制类型转换前，先使用 instanceof 进行判断。

类型4：DLS_DEAD_LOCAL_STORE局部变量被赋值，但是后续局部变量右没有被使用。

解决办法：根据业务逻辑，确定是使用全局变量还是需要删除该局部变量

类型5：NP_LOAD_OF_KNOWN_NULL_VALUE 对象已经明确是null了, 后面的代码还在使用该对象, 存在空指针隐患。

解决方法：若对象已经明显为null，分析逻辑，将后面使用null对象的方法去除掉，防止出现空指针异常。类型6：RCN_REDUNDANT_NULLCHECK_OF_NONNULL_VALUE 冗余的对象判空处理。

解决办法：对于new出来的对象，不需要再判空处理，删除即可

类型7：RCN_REDUNDANT_NULLCHECK_WOULD_HAVE_BEEN_A_NPE 字符串判空检查前，先进行使用了

解决办法：需要判断非空后再使用

类型8：ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD 变量声明成了static，但是在方法中赋值。

解决办法：静态变量在声明时赋值，否则不使用static声明

类型9：UWF_FIELD_NOT_INITIALIZED_IN_CONSTRUCTOR 在构造器中没有初始化字段，稍后也没有进行判空操作就解引用这个字段

解决办法：给字段初始化值。

类型10：DC_DOUBLECHECK 可能的双重检查字段。

解决办法：删除其中一个检查

类型11：DM_STRING_TOSTRING 方法对一个String对象调用toString()方法

解决办法：删除toString()方法。

类型12：SBSC_USE_STRINGBUFFER_CONCATENATION 方法在一个循环中使用“+”运算符拼接字符串。

解决办法：使用StringBuffer或者StringBuilder重用对象

类型13：SS_SHOULD_BE_STATIC final成员变量表示常量，只能被赋值一次，赋值后值不再改变。这个类包含的一个final变量初始化为编译时静态值。考虑变成静态常量解决办法：增加static关键字。

类型14：URF_UNREAD_FIELD变量或方法没有被使用到

解决办法：根据业务逻辑，确定是否需要使用。不用代码删除或注释掉

类型15：LI_LAZY_INIT_STATIC 对static属性进行了延迟初始化

解决方法：在属性声明的时候就做了初始化。

类型16：STCAL_INVOKE_ON_STATIC_DATE_FORMAT_INSTANCE 调用静态DateFormat

解决方法：直接在方法里使用

类型17：RpC_REPEATED_CONDITIONAL_TEST 重复条件测试

解决办法：去掉重复条件

类型18：ES_COMPARING_STRINGS_WITH_EQ 使用==或!=运算符比较String对象

解决办法：去掉==或!=运算符，改为equals比较

类型19：FE_FLOATING_POINT_EQUALITY 浮点数的相等性测试

解决办法：如果要求值必须准确，可以考虑使用固定精度类型，如BigDecimal类型的值来比较

类型20：NM_METHOD_NAMING_CONVENTION 方法名应当以小写字母开头

解决办法：把方法名的第一个字母改为小写

类型21：NM_FIELD_NAMING_CONVENTION 字段名应当以小写字母开头

解决办法：把字段名的第一个字母改为小写

类型22：ICAST_INTEGER_MULTIPLY_CAST_TO_LONG 将整数乘法运算的结果转换为long型

解决办法：将参数提前转为long再进行乘法运算

类型23：PZLA_PREFER_ZERO_LENGTH_ARRAYS 考虑返回一个长度为零的数组，而不是返回空引用

解决办法：

类型24：DP_DO_INSIDE_DO_PRIVILEGED 调用了应当只能在doPrivileged代码块中调用的方法

解决办法：增加doPrivileged块

类型25：WMI_WRONG_MAP_ITERATOR 使用keySet迭代器无效，请使用entrySet迭代器代替

解决办法：使用entrySet迭代器代遍历

类型26：DM_BOXED_PRIMITIVE_TOSTRING 方法仅仅为了调用toString方法而分配一个已封装基本类型

解决办法：使用String.valueOf()替代toString()

类型27：UCF_USELESS_CONTROL_FLO无用的控制流

解决办法：直接删掉。

类型28：SF_SWITCH_FALLTHROUGH switch(){}有代码的case分支没有break

解决办法：修改结构或者添加break

29 MS_MUTABLE_ARRAY (findbug级别为高)

Bug描述: A final static field references an array and can be accessed by malicious code or by accident from another package. This code can freely modify the contents of the array. Bug根本原因： 定义static final类型的数组的原意是不允许修改此数组；但代码仍可修改数组内容。
Bug解决方案：

定义不可变的数组，即先定义private的数组，再将数组转换为public类型的List。

Bug修改样例：
修改前

private static final String[] ERR_PORT_CODE_STRING = {"OTHER ERROR",“BASE DATA ERROR”,“NOTE ERROR”,“STOCK ERROR”};//分别对应上面得编码得位置

修改后

private static final String[] ERR_PORT_CODE_STRING_DEFINE = {"OTHER ERROR",“BASE DATA ERROR”,“NOTE ERROR”,“STOCK ERROR”};//分别对应上面得编码得位置
public static final List ERR_PORT_CODE_LIST = Collections.unmodifiableList(Arrays.asList(ERR_PORT_CODE_STRING_DEFINE));

1、NP_NULL_PARAM_DEREF（引用NULL参数）

方法在参数可能为NULL的前提下没有进行控制判定而直接使用引用，很有可能导致空指针问题。修改方法：判定参数是否为NULL

2、RCN_REDUNDANT_NULLCHECK_OF_NONNULL_VALUE（多余判空）

通常我们写代码会进行参数判空。但是往往由于习惯性问题，可能会对每个使用到的地方都进行一次判定，这样往往会导致重复判空。还有一种情况，就是前面使用的时候没有判空，却在后面是使用时候进行了判定，这种情况也视为多余判空。修改方法：对于第一种情况，规划好判空逻辑，在当前分支已经进行过判定的条件下，无需再次进行判定。而对于第二种情况，则可能需要在前面为判空的使用地方加判定条件，然后去除后面的判定。

3、ES_COMPARING_STRINGS_WITH_EQ（使用“==”或者“!=”进行字符串比较）
原因大家懂得，所以老实使用equals方法吧。

4、SBSC_USE_STRINGBUFFER_CONCATENATION（循环体中使用“+”进行字符串连接）
每次循环里的字符串+连接，都会新产生一个string对象，在java中，新建一个对象的代价是很昂贵的，特别是在循环语句中，效率较低

修改方法：使用StringBuffer或者StringBuilder重用对象

5、DMI_INVOKING_TOSTRING_ON_ARRAY（对数组使用toString）

array[].toString只会产生一个类似C@16f0472这种格式几乎毫无意义的字符串。而往往使用此方法的是想获得的都是遍历得到数组中每个值。建议尽量不要使用此种设计方法。如果非要获取数组中所有项的值，可以使用Arrays.toString(array[])

6、DM_BOOLEAN_CTOR

不必创建一个新的Boolean对象，使用Boolean.valueOf方法可以重用Boolean.FALSE和Boolean.TRUE对象

7、DM_NUMBER_CTOR

FindBugs推荐使用Integer.ValueOf(int)代替new Integer(int)，因为这样可以提高性能。如果当你的int值介于-128～127时，Integer.ValueOf(int)的效率比Integer(int)快大约3.5倍

8、BC_VACUOUS_INSTANCEOF

通常为了判定某个类是某种类型都会是instanceof，但往往可能因为过于小心，需要判定的类就是那个类型，这个时候，instanceof永远为true

修改方法：去掉instanceof检查

9、WMI_WRONG_MAP_ITERATOR（错误的Map迭代方法）

很多人都使用keySet遍历Map，没错，但是效率很低，先一个一个的把key遍历，然后在根据key去查找value，这是多此一举的，更好的做法是遍历entry然后直接从entry得到value,它们的执行效率大概为1.5:1

10、DB_DUPLICATE_SWITCH_CLAUSES

在两个switch分支使用了同样的代码

11、SF_SWITCH_NO_DEFAULT

switch无default分支

12、DM_GC

System.gc()只是建议，不是命令，JVM不能保证立刻执行垃圾回收。

System.gc()被显示调用时，很大可能会触发Full GC，而Full GC对整个堆进行整理

13、DP_DO_INSIDE_DO_PRIVILEGED

此代码调用一个方法，需要一个安全权限检查。如果此代码将被授予安全权限，但可能是由代码不具有安全权限调用，则需要调用发生在一个doPrivileged的块。

一般情况下，我们并不能对类的私有字段进行操作，利用反射也不例外，但有的时候，例如要序列化的时候，我们又必须有能力去处理这些字段，这时候，我们就需要调用AccessibleObject上的setAccessible()方法来允许这种访问，而由于反射类中的Field，Method和Constructor继承自AccessibleObject，因此，通过在这些类上调用setAccessible()方法，我们可以实现对这些字段的操作。但有的时候这将会成为一个安全隐患，为此，我们可以启用java.security.manager来判断程序是否具有调用setAccessible()的权限。

修改方法：将调用放在在一个doPrivileged的块内。

AccessController.doPrivileged(new PrivilegedAction() { public Object run() { AbstractMethodWrapper.this.executeMethod.setAccessible(true); return null; }

});

14、HE_EQUALS_NO_HASHCODE

方法定义了equals 方法却没有定义hashCode。

有时，为了需要会重写equals方法，而此时也必须重写hashCode方法。这样才能保证对象是否相等的一致性，尤其实在使用诸如HashSet和HashMap的场景下。