
![image](https://github.com/user-attachments/assets/b7fbd774-33c5-48ac-ae39-c922c69b00f7)

![image](https://github.com/user-attachments/assets/9c72ee08-1ca2-47d9-84b6-1b1303e23a75)

![image](https://github.com/user-attachments/assets/57ecd71b-a133-4b2d-b430-4359877516a0)

![image](https://github.com/user-attachments/assets/e63bd02d-4386-408d-aaf4-82f5b0007e1e)

![image](https://github.com/user-attachments/assets/ce5845b3-cebf-4a1c-8b01-bd8e4d368211)

![image](https://github.com/user-attachments/assets/9cfefb87-2587-49cf-a79a-d4cd3d532a70)

A watermark in Spark Structured Streaming is a mechanism to handle late-arriving data by defining a threshold for how long Spark waits for late events during windowed aggregations or stateful streaming operations. By specifying a watermark using .withWatermark("event_time_column", "delay"), Spark tracks the maximum event time seen and will only wait for data up to the specified delay after the event time before finalizing results and freeing memory.

For example, if a watermark of 10 minutes is set, Spark will wait for late data up to 10 minutes after the window ends before considering the window complete. This ensures more accurate results when data can arrive late, but also prevents unbounded memory growth by allowing old state to be discarded



![image](https://github.com/user-attachments/assets/7dd01c5e-0936-4478-b79d-1870e0bb7ade)

![image](https://github.com/user-attachments/assets/faa3a236-f881-479a-aade-f81dd5bcdde6)

![image](https://github.com/user-attachments/assets/281ec63c-dc8a-4dfe-ac8f-e7f1e365507f)

![image](https://github.com/user-attachments/assets/9acbc35c-559c-4e73-92bf-eb17a7915633)

![image](https://github.com/user-attachments/assets/4fde72eb-0dcd-4aef-9302-97b85f8e828c)

![image](https://github.com/user-attachments/assets/793faba5-8a68-462c-932c-eb4980e6d107)

![image](https://github.com/user-attachments/assets/64c3b0cc-9753-453f-a7fc-35b6caea7a8c)

![image](https://github.com/user-attachments/assets/35047db8-0d39-4683-9fb9-7c1e41105e78)

![image](https://github.com/user-attachments/assets/7ed63adc-8610-4bb2-a641-6f10ef01b75f)

![image](https://github.com/user-attachments/assets/fe04cae6-51c0-4497-9ca1-a68bab1ac767)

![image](https://github.com/user-attachments/assets/4ed26c5d-d105-4665-aff7-08f95d2e7246)

![image](https://github.com/user-attachments/assets/76749a95-1d0f-46d6-9e94-1ac04794bfeb)

![image](https://github.com/user-attachments/assets/34c6b21d-16f7-4c9b-99f4-42a7b08c108f)

![image](https://github.com/user-attachments/assets/5e13f536-48ff-4b1f-bfad-d9df167cb802)

![image](https://github.com/user-attachments/assets/1d111c0d-1365-43a2-a53a-08f89bef3c4f)



<img width="955" alt="image" src="https://github.com/user-attachments/assets/1243a915-fa50-4202-ab6f-f01984d6dd0d" />

<img width="947" alt="image" src="https://github.com/user-attachments/assets/42936554-da1f-4422-bfde-93f8762ff69d" />

<img width="935" alt="image" src="https://github.com/user-attachments/assets/c3857cd3-7c0e-4a82-8ddb-659b934cedb7" />
<img width="897" alt="image" src="https://github.com/user-attachments/assets/7daa13e9-5042-49ee-a5f9-9682f4874bbf" />
<img width="887" alt="image" src="https://github.com/user-attachments/assets/2c3edf22-a11c-4e05-91ff-430c77decdac" />

<img width="545" alt="image" src="https://github.com/user-attachments/assets/e3788fcf-2cd2-4c45-a5cf-2f6e512711d4" />

<img width="551" alt="image" src="https://github.com/user-attachments/assets/14210734-33d9-4e5a-b0ad-0a0b5a784914" />

<img width="578" alt="image" src="https://github.com/user-attachments/assets/7c34eb15-e358-4245-bb46-a9488906ddc5" />

<img width="587" alt="image" src="https://github.com/user-attachments/assets/6312da77-13f7-489f-b13b-e3b726db1439" />

<img width="533" alt="image" src="https://github.com/user-attachments/assets/da1946c1-0b03-44a3-ad46-dac159b5420f" />

