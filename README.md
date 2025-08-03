# bypass-anti-debug-anti-vm

VMPProtect'in (3.2 öncesi) **anti-debug** & **anti-virtual machine (anti-VM)** 

## Genel Bakış

VMP, programları korumak için çok sayıda **anti-debug** ve **anti-virtual machine** methodu kullanır, bu da programlarda **debugging** işlemini zorlaştırır. VMP,  **user mode debugger**, **kernel mode debugger**, **virtual machine detection** ve gibi durumları gösteren bir `DWORD FLAG` saklar. `FLAG` değişkenini **memory**'de nasıl bulunacağını ve tüm **anti-debug** ile **VM-detection** tekniklerini atlatmak için ve nasıl customize edebilirsiniz:

## Detaylar

1.  **VMP örneğini `windbg` ile yükleyin.**

    ```
    g $exentry
    ```

    VMP sampleini açtıktan sonra **entry point**' i bulmak için bu komutu kullanın.

2.  **`kernel32!LocalAlloc` üzerinde bir **breakpoint** ayarlayın.**

    ```
    ba e1 kernel32!LocalAlloc; g;
    ```

    `kernel32!LocalAlloc` üzerinde bir **hardware breakpoint** ayarlayın 

3.  **`FLAG` değişkenini arayın.**

    ```
    s @esp L1000 sample_image_default_load_base_address sample_image_current_load_base_address
    ```

    **Stack**'in üstünden, `0x1000` baytlık bir aralık içinde `FLAG` değişkenini arayın. Örneğin **default image base address** `0x400000` ve **current image load base address** `0xd60000` ise şu şekilde yazmalısınız:

    ```
    s @esp L1000 40 00 00 00 d6 00 00 00
    ```

4.  **Değişkeni sıfıra değiştirin.**

    `FLAG` değişkeni, **current image load base**'in hemen yanında bulunur. Eğer önceki arama adımının sonucu `0x12345678` ise, şunu yazın:

    ```
    ed 0x12345678+8 0
    ```
