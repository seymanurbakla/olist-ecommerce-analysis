# Olist E-Commerce Sales Analysis

Brezilya'nın en büyük pazaryeri platformlarından biri olan **Olist**'in 2016-2018 yılları arasındaki 99.000+ sipariş verisi üzerinde yapılan keşifsel veri analizi (EDA) çalışması. Bu proje, sipariş trendlerini ve ödeme davranışlarını inceleyerek e-ticaret performansına ilişkin bulgular sunmaktadır.

## Veri Seti

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) kullanılmıştır. Veri seti, 2016-2018 yılları arasında birden fazla pazaryerinde verilen 99.441 siparişe ait sipariş durumu, ödeme bilgisi ve teslimat verilerini içermektedir.

## Kullanılan Teknolojiler

- **Python**
- **Pandas** – veri temizleme ve dönüştürme
- **Matplotlib** – veri görselleştirme
- **Jupyter Notebook** – analiz ortamı

## Bulgular

### 1. Aylık Sipariş Trendi

![Order Trend](order_trend.png)

- Analiz, 4 Eylül 2016 – 17 Ekim 2018 tarihleri arasındaki 772 günlük veriyi kapsamaktadır.
- Siparişlerin **%97,02**'si başarıyla teslim edilmiş (`delivered`) durumdadır; analiz bu siparişler üzerinden yapılmıştır.
- Aylık sipariş hacmi, 2016 sonundan 2017 ortasına kadar istikrarlı bir büyüme göstermiştir.
- En yoğun ay **Kasım 2017** olmuştur (**7.289 sipariş**) — bu artışın Black Friday dönemine denk gelmesi dikkat çekicidir.

### 2. Ödeme Yöntemi ve Taksit Analizi

![Payment Analysis](payment_analysis.png)

- Siparişlerin **%73,92**'si kredi kartı ile ödenmiştir; bu, Brezilya pazaryerinde kredi kartının en yaygın ödeme yöntemi olduğunu göstermektedir.
- Diğer ödeme yöntemleri arasında boleto (**%19,04**), voucher (**%5,56**) ve banka kartı (**%1,47**) yer almaktadır.
- Kredi kartı ile yapılan ödemelerin **%33,15**'i tek çekim (1 taksit) ile gerçekleştirilmiştir.
- 2 ve 3 taksit seçenekleri de sırasıyla **%16,16** ve **%13,62** ile yaygın kullanılan diğer seçeneklerdir; bu durum müşterilerin taksitli ödemeye olan ilgisini ortaya koymaktadır.

## Proje Yapısı

```
├── dashboard.ipynb        # Sipariş trendi ve ödeme analizi
├── analysis.ipynb          # Detaylı keşifsel veri analizi
├── order_trend.png          # Aylık sipariş trendi görseli
├── payment_analysis.png     # Taksit dağılımı görseli
└── README.md
```

## Kurulum ve Çalıştırma

```bash
git clone https://github.com/seymanurbakla/olist-ecommerce-analysis.git
cd olist-ecommerce-analysis
pip install pandas matplotlib jupyter
jupyter notebook dashboard.ipynb
```

> Not: Veri seti dosyaları (`olist_orders_dataset.csv`, `olist_order_payments_dataset.csv` vb.) boyut sebebiyle repoya eklenmemiştir. [Kaggle sayfasından](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) indirip proje klasörüne eklemeniz gerekmektedir.

---

# English

## Olist E-Commerce Sales Analysis

An exploratory data analysis (EDA) project on 99,000+ orders from **Olist**, one of Brazil's largest marketplace platforms, covering the period 2016-2018. This project examines order trends and payment behavior to surface insights about e-commerce performance.

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). The dataset contains order status, payment, and delivery information for 99,441 orders placed across multiple marketplaces between 2016 and 2018.

## Tech Stack

- **Python**
- **Pandas** – data cleaning and transformation
- **Matplotlib** – data visualization
- **Jupyter Notebook** – analysis environment

## Key Findings

### 1. Monthly Order Trend

![Order Trend](order_trend.png)

- The analysis covers 772 days, from September 4, 2016 to October 17, 2018.
- **97.02%** of all orders were successfully `delivered`; the analysis is based on these orders.
- Monthly order volume showed steady growth from late 2016 through mid-2017.
- The peak month was **November 2017** with **7,289 orders** — notably aligning with the Black Friday period.

### 2. Payment Method & Installment Analysis

![Payment Analysis](payment_analysis.png)

- **73.92%** of orders were paid via credit card, making it the dominant payment method on the Brazilian marketplace.
- Other payment methods include boleto (**19.04%**), voucher (**5.56%**), and debit card (**1.47%**).
- **33.15%** of credit card payments were made in a single installment.
- 2 and 3 installments were also common, at **16.16%** and **13.62%** respectively, indicating strong customer preference for installment-based payments.

## Project Structure

```
├── dashboard.ipynb        # Order trend and payment analysis
├── analysis.ipynb          # Detailed exploratory data analysis
├── order_trend.png          # Monthly order trend chart
├── payment_analysis.png     # Installment distribution chart
└── README.md
```

## Setup & Usage

```bash
git clone https://github.com/seymanurbakla/olist-ecommerce-analysis.git
cd olist-ecommerce-analysis
pip install pandas matplotlib jupyter
jupyter notebook dashboard.ipynb
```

> Note: Dataset files (`olist_orders_dataset.csv`, `olist_order_payments_dataset.csv`, etc.) are not included in this repo due to size. Download them from the [Kaggle page](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and place them in the project folder.

## License

This project is licensed under the MIT License.
