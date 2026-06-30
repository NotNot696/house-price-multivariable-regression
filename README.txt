پیش بینی قیمت خانه با رگرسیون چندمتغیره

پیش بینی قیمت متوسط خانه های کالیفرنیا با استفاده از رگرسیون خطی چندمتغیره


درباره پروژه

این پروژه از دیتاست California Housing برای پیش بینی قیمت خانه استفاده می کند.

دیتاست
تعداد رکوردها: 20640
تعداد ویژگی ها: 8 ویژگی
متغیر هدف: MedHouseVal (قیمت متوسط خانه به صدها هزار دلار)

ویژگی ها
MedInc: درآمد متوسط منطقه
HouseAge: میانگین سن خانه ها
AveRooms: میانگین تعداد اتاق ها
AveBedrms: میانگین تعداد اتاق خواب ها
Population: جمعیت منطقه
AveOccup: میانگین تعداد ساکنان
Latitude: عرض جغرافیایی
Longitude: طول جغرافیایی


نتایج مدل

R2 Score: 0.6098
RMSE: 0.7118 (حدود 71180 دلار)
MAE: 0.5284 (حدود 52840 دلار)



تکنولوژی ها

Python 
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn (LinearRegression, StandardScaler)




نحوه اجرا

git clone https://github.com/NotNot696/house-price-multivariable-regression.git
cd house-price-multivariable-regression
pip install -r requirements.txt
jupyter notebook notebooks/multivariable_regression.ipynb


مجوز

MIT License


نویسنده:
امیر ارسلان فرهمند

GitHub: https://github.com/NotNot696