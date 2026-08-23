import streamlit as st
import pandas as pd
import datetime

# ضبط إعدادات الصفحة
st.set_page_config(
    page_title="منصة أصلان | Aslan Ledger",
    page_icon="🛡️",
    layout="wide"
)

# تحسين تنسيق الواجهة لتشبه المنصات الاحترافية (RTL support)
st.markdown("""
    <style>
    .main {
        direction: rtl;
        text-align: right;
    }
    div[data-baseweb="select"] {
        direction: rtl;
    }
    .stCard {
        background-color: #f8f9fa;
        padding: 15px;
        border-radius: 10px;
        border: 1px solid #e0e0e0;
        margin-bottom: 10px;
    }
    </style>
""", unsafe_allow_html=True)

# 1. قاعدة بيانات محاكاة للأصول التراثية والجهزة بالتوثيق
@st.cache_data
def load_aslan_data():
    return pd.DataFrame([
        {
            "id": "ASLN-9021",
            "title": "صقر شاهين بحري أصيل",
            "category": "طيور وصقور",
            "price_usd": 45000,
            "dna_verified": True,
            "blockchain_hash": "0x7a8b...99a1",
            "origin": "السعودية",
            "age_years": 2,
            "authenticity_score": 98.5,
            "date_added": "2026-01-15"
        },
        {
            "id": "ASLN-4012",
            "title": "مهر عربي أصيل (فرع كحيلان)",
            "category": "خيول عربية",
            "price_usd": 120000,
            "dna_verified": True,
            "blockchain_hash": "0x3f1c...44b2",
            "origin": "مصر",
            "age_years": 3,
            "authenticity_score": 99.9,
            "date_added": "2026-02-10"
        },
        {
            "id": "ASLN-1108",
            "title": "بيت تراثي في جده التاريخية",
            "category": "عقارات تاريخية",
            "price_usd": 850000,
            "dna_verified": False,
            "blockchain_hash": "0x8d9e...11c4",
            "origin": "السعودية",
            "age_years": 110,
            "authenticity_score": 91.0,
            "date_added": "2025-11-20"
        },
        {
            "id": "ASLN-5541",
            "title": "ناقة هجين من سلالة حمران",
            "category": "هجن أصيلة",
            "price_usd": 65000,
            "dna_verified": True,
            "blockchain_hash": "0x1b2a...33d9",
            "origin": "الإمارات",
            "age_years": 4,
            "authenticity_score": 96.0,
            "date_added": "2026-03-01"
        },
        {
            "id": "ASLN-3099",
            "title": "مخطوطة قرآنية مذهبة (القرن 11)",
            "category": "قطع تراثية وفنية",
            "price_usd": 210000,
            "dna_verified": False,
            "blockchain_hash": "0x9c4f...88e5",
            "origin": "المغرب",
            "age_years": 450,
            "authenticity_score": 94.2,
            "date_added": "2026-01-02"
        }
    ])

df = load_aslan_data()

# الهيدر الرئيسي للمنصة
st.title("🛡️ منصة أصلان | Aslan Ledger")
st.caption("المنصة الأولى لتوثيق وتداول الأصول الثمينة والتراثية بالبصمة الجينية والبلوك تشين")
st.divider()

# --- القائمة الجانبية: نظام الفلاتر المتقدم ---
st.sidebar.header("🔍 فلاتر البحث والتوثيق")

# 1. فلتر البحث بالاسم أو الكود
search_query = st.sidebar.text_input("ابحث باسم الأصل أو الكود التعريفى:", "")

# 2. فلتر الفئات
categories = ["الكل"] + list(df["category"].unique())
selected_category = st.sidebar.selectbox("فئة الأصل:", categories)

# 3. فلتر دولة المنشأ
origins = ["الكل"] + list(df["origin"].unique())
selected_origin = st.sidebar.selectbox("دولة المنشأ:", origins)

# 4. فلتر نطاق السعر (USD)
min_p = int(df["price_usd"].min())
max_p = int(df["price_usd"].max())
price_range = st.sidebar.slider("نطاق السعر ($):", min_p, max_p, (min_p, max_p))

# 5. فلتر درجة التوثيق الجيني والبلوك تشين
dna_only = st.sidebar.checkbox("عرض الأصول الموثقة جينياً فقط (DNA)")

min_score = st.sidebar.slider("الحد الأدنى لنسبة الأصالة والتاريخ (%):", 80.0, 100.0, 90.0)

# --- تطبيق الفلاتر على البيانات ---
filtered_df = df.copy()

if search_query:
    filtered_df = filtered_df[
        filtered_df["title"].str.contains(search_query, case=False) | 
        filtered_df["id"].str.contains(search_query, case=False)
    ]

if selected_category != "الكل":
    filtered_df = filtered_df[filtered_df["category"] == selected_category]

if selected_origin != "الكل":
    filtered_df = filtered_df[filtered_df["origin"] == selected_origin]

filtered_df = filtered_df[
    (filtered_df["price_usd"] >= price_range[0]) & 
    (filtered_df["price_usd"] <= price_range[1])
]

if dna_only:
    filtered_df = filtered_df[filtered_df["dna_verified"] == True]

filtered_df = filtered_df[filtered_df["authenticity_score"] >= min_score]

# --- عرض النتائج والإحصائيات ---
col_stat1, col_stat2, col_stat3 = st.columns(3)
col_stat1.metric("إجمالي الأصول المطابقة", f"{len(filtered_df)} أصل")
col_stat2.metric("متوسط السعر", f"${filtered_df['price_usd'].mean():,.0f}" if len(filtered_df) > 0 else "$0")
col_stat3.metric("نسبة الأصول الموثقة بالـ DNA", f"{(len(filtered_df[filtered_df['dna_verified']])/len(filtered_df)*100):.0f}%" if len(filtered_df) > 0 else "0%")

st.subheader("📋 الأصول المتاحة للتوثيق والتداول")

if filtered_df.empty:
    st.warning("لا توجد أصول تطابق معايير الفلاتر المحددة.")
else:
    for _, row in filtered_df.iterrows():
        with st.container():
            st.markdown(f"""
            <div class="stCard">
                <h3>{row['title']} <span style="color:gray; font-size: 16px;">({row['id']})</span></h3>
                <p><b>الفئة:</b> {row['category']} | <b>المنشأ:</b> {row['origin']} | <b>العمر:</b> {row['age_years']} سنة</p>
                <p><b>السعر:</b> ${row['price_usd']:,} USD</p>
                <p><b>رمز البلوك تشين (NFT Hash):</b> <code>{row['blockchain_hash']}</code></p>
                <p><b>نسبة التوثيق التراثي:</b> {row['authenticity_score']}%</p>
            </div>
            """, unsafe_allow_html=True)
            
            col_btn1, col_btn2 = st.columns([1, 4])
            with col_btn1:
                if row['dna_verified']:
                    st.success("🧬 موثق جينياً")
                else:
                    st.info("📜 توثيق مستندي")
            with col_btn2:
                if st.button(f"عرض شهادة التوثيق والأصالة الرسمية", key=row['id']):
                    st.json({
                        "الرمز التعريفى": row['id'],
                        "الحالة الجينية": "مطابق لسلالات الفئة الأولى" if row['dna_verified'] else "غير خاضع للفحص الجيني",
                        "عقد البلوك تشين": row['blockchain_hash'],
                        "تاريخ التسجيل": row['date_added']
                    })
            st.divider()
            
