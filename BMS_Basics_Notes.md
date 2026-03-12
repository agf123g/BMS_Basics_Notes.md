BMS核心功能（面试高频）
SOC估算：安时积分法 + 开路电压校正（需温度补偿）
均衡管理：被动均衡（电阻耗散） vs 主动均衡（电容/电感转移）
安全保护：过压/欠压/过流/过温/短路（需硬件+软件双重保护）
通信接口：CAN总线（主流通用车规协议）

与嵌入式开发关联
伪代码：BMS电压采样任务（FreeRTOS）
void vBMSTask(void *pvParameters) {
    while(1) {
        float voltage = ADC_Read(CHANNEL_BAT); // 读取电池电压
        if(voltage > OVERVOLTAGE_THRESHOLD) {
            CAN_Send_Alarm(OVERVOLTAGE); // 通过CAN发送报警
            Relay_Control(OFF);          // 切断继电器
        }
        vTaskDelay(100); // 100ms采样周期
    }
}
