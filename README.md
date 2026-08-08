<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كتاب المؤسس الذهبي - لتعليم الإنجليزية للأطفال</title>
    
    <!-- استدعاء خط Cairo -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        body { font-family: 'Cairo', sans-serif; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased">

    <div class="min-h-screen flex flex-col justify-between">
        <!-- شريط الإعلانات العلوي -->
        <div class="bg-amber-400 text-slate-900 text-center py-2.5 font-bold text-sm md:text-base shadow-sm">
            🎉 عرض لفترة محدودة: احصل على النسخة الرقمية (PDF) بخصم 75% + هدية مفاجأة!
        </div>

        <!-- الهيدر القسم الرئيسي -->
        <header class="bg-slate-900 text-white py-16 px-4 text-center relative overflow-hidden">
            <div class="max-w-3xl mx-auto relative z-10">
                <span class="bg-amber-400/20 text-amber-300 text-xs md:text-sm font-bold px-4 py-1.5 rounded-full inline-block mb-4 border border-amber-400/30">
                    🌟 التمهيد الأقوى لتعليم الأطفال
                </span>
                <h1 class="text-4xl md:text-6xl font-black text-amber-400 mb-6 leading-tight">
                    كتاب المؤسس الذهبي
                </h1>
                <p class="text-lg md:text-xl text-slate-300 mb-10 max-w-2xl mx-auto leading-relaxed">
                    البداية المثالية لتأسيس طفلك في اللغة الإنجليزية، من الحروف والأصوات إلى تكوين الجمل بكل سهولة ومرح.
                </p>
                
                <!-- صندوق السعر والطلب -->
                <div class="bg-white text-slate-900 rounded-2xl p-6 md:p-8 max-w-md mx-auto shadow-2xl border-4 border-amber-400/20">
                    <div class="flex justify-center items-center gap-4 mb-6">
                        <span class="text-slate-400 line-through text-2xl font-semibold">320 ج.م</span>
                        <span class="text-4xl md:text-5xl font-black text-emerald-600">80 ج.م</span>
                    </div>
                    <p class="text-xs text-slate-500 mb-6 font-medium">📥 تحميل فوري بصيغة PDF يعمل على الجوال والكمبيوتر والتابلت</p>
                    
                    <a 
                        href="#order-section" 
                        class="block w-full bg-amber-400 hover:bg-amber-500 text-slate-900 font-black py-4 rounded-xl text-lg shadow-lg hover:shadow-xl transition duration-300 text-center"
                    >
                        اطلب نسختك الآن (دفع آمن) 🚀
                    </a>
                </div>
            </div>
        </header>

        <!-- قسم المميزات -->
        <section class="py-16 px-4 max-w-6xl mx-auto w-full">
            <h2 class="text-3xl md:text-4xl font-black text-center text-slate-900 mb-4">لماذا كتاب المؤسس الذهبي؟</h2>
            <p class="text-center text-slate-600 mb-12 max-w-xl mx-auto">صُمم خصيصاً ليناسب عقلية الأطفال ويحول التعلم إلى متعة حقيقية.</p>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white p-8 rounded-2xl shadow-md hover:shadow-xl transition duration-300 border border-slate-100 text-center">
                    <div class="text-5xl mb-4">🔤</div>
                    <h3 class="text-xl font-bold mb-3 text-slate-900">تأسيس الحروف والأصوات</h3>
                    <p class="text-slate-600 leading-relaxed">خطوة بخطوة من إتقان كتابة الحروف ومعرفة أصواتها الصحيحة (Phonics) إلى القراءة بثقة.</p>
                </div>
                <div class="bg-white p-8 rounded-2xl shadow-md hover:shadow-xl transition duration-300 border border-slate-100 text-center">
                    <div class="text-5xl mb-4">🎨</div>
                    <h3 class="text-xl font-bold mb-3 text-slate-900">أنشطة تفاعلية وتلوين</h3>
                    <p class="text-slate-600 leading-relaxed">تمارين وتلوين ممتعة تحفز الإبداع وتثبت المعلومات في ذهن الطفل دون ملل.</p>
                </div>
                <div class="bg-white p-8 rounded-2xl shadow-md hover:shadow-xl transition duration-300 border border-slate-100 text-center">
                    <div class="text-5xl mb-4">⚡</div>
                    <h3 class="text-xl font-bold mb-3 text-slate-900">تحميل فوري ومباشر</h3>
                    <p class="text-slate-600 leading-relaxed">بمجرد إتمام الطلب أو الدفع، يصبح الكتاب بين يديك فوراً لتتمكن من طباعته في أي وقت.</p>
                </div>
            </div>
        </section>

        <!-- قسم نموذج الطلب -->
        <section id="order-section" class="bg-slate-200 py-16 px-4">
            <div id="form-container" class="max-w-md mx-auto bg-white rounded-3xl shadow-xl p-8 border border-slate-300">
                <h2 class="text-2xl font-black text-slate-900 text-center mb-2">احجز نسختك الآن</h2>
                <p class="text-slate-600 text-center text-sm mb-8">املأ البيانات أدناه وسنتواصل معك فوراً لتأكيد إرسال الكتاب.</p>
                
                <form id="orderForm" class="flex flex-col gap-4">
                    <div>
                        <label class="block text-sm font-bold text-slate-700 mb-1">الاسم الكامل</label>
                        <input 
                            type="text" 
                            id="userName"
                            placeholder="اكتب اسمك هنا" 
                            class="w-full p-3.5 rounded-xl border border-slate-300 focus:outline-none focus:border-amber-500 font-medium" 
                            required 
                        />
                    </div>
                    <div>
                        <label class="block text-sm font-bold text-slate-700 mb-1">رقم الهاتف (واتساب)</label>
                        <input 
                            type="tel" 
                            id="userPhone"
                            placeholder="01xxxxxxxxx" 
                            class="w-full p-3.5 rounded-xl border border-slate-300 focus:outline-none focus:border-amber-500 font-medium" 
                            required 
                        />
                    </div>
                    <button 
                        type="submit" 
                        class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-4 rounded-xl shadow-lg transition duration-300 mt-2 text-lg"
                    >
                        تأكيد الطلب والحصول على الكتاب
                    </button>
                </form>
            </div>
        </section>

        <!-- الفوتر -->
        <footer class="bg-slate-900 text-slate-400 py-8 text-center text-sm border-t border-slate-800">
            <p>© 2026 كتاب المؤسس الذهبي. جميع الحقوق محفوظة.</p>
        </footer>
    </div>

    <script>
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('userName').value;
            const phone = document.getElementById('userPhone').value;
            
            // هنا يمكنك إضافة كود إرسال البيانات لسيرفر أو جوجل شيت مستقبلاً
            
            // استبدال محتوى النموذج برسالة النجاح
            document.getElementById('form-container').innerHTML = `
                <div class="bg-emerald-50 border border-emerald-200 text-emerald-800 p-6 rounded-2xl text-center">
                    <div class="text-4xl mb-2">✅</div>
                    <h3 class="font-bold text-lg mb-1">تم إرسال طلبك بنجاح يا ${name}!</h3>
                    <p class="text-sm">سنتواصل معك على الرقم (${phone}) في أسرع وقت لإتمام التسليم.</p>
                </div>
            `;
        });
    </script>
</body>
</html>
