The following items can be customised:-
* **Minimum and Maximum Scale limits**  
    The default minimum scale is `0.5f` or 50% of the original size.  
    The default maximum scale is `2.0f` or 200% of the original size.  
    These can be viewed/changed  
    *  Programmatically  
       ``` java
       getMinScale();  
       setMinScale(float);  
       getMaxScale();
       setMaxScale(float);  

* **Scrollbars**  
    `FixedHeaderTableLayout` supports standard view scrollbars.  
    These can be enabled via the standard XML properties e.g.  
    ``` xml
    android:scrollbars="horizontal|vertical"
    android:fadeScrollbars="false"
    android:scrollbarSize="10dp"
    android:scrollbarStyle="insideOverlay"
    ```
