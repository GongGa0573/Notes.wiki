仿真文件： primary发送数据，mirror接收数据
 
// {{{ SRIO_EXAMPLE_DESIGN (primary) instantation -----------------
srio_example_top_srio_gen2_0
 //// NOTE: uncomment these lines to simulate packet transfer
 #(
      .SIM_VERBOSE                (0),//(1),
      .VALIDATION_FEATURES     (1),//(1), 这里设置primary为发送端，其他全部设置为0即可
      .QUICK_STARTUP           (0),//(0),
      .STATISTICS_GATHERING           (0),//(0),
      .C_LINK_WIDTH        (0) //(1)
  )
   srio_example_top_primary
     (.sys_clkp                (sys_clkp),
      .sys_clkn                (sys_clkn),

      .sys_rst                 (sys_rst),

      .srio_rxn0               (srio_rxn0),
      .srio_rxp0               (srio_rxp0),

      .srio_txn0               (srio_txn0),
      .srio_txp0               (srio_txp0),

      .sim_train_en            (1'b1),
      .led0                    (led0_primary)

     );
  // }}} End of SRIO_EXAMPLE_DESIGN (primary) instantiation ---------


  // {{{ SRIO_EXAMPLE_DESIGN (mirror) instantation ------------------
  srio_example_top_srio_gen2_0
 //// NOTE: uncomment these lines to simulate packet transfer
 #(
      .SIM_VERBOSE                (0),//(1),
      .VALIDATION_FEATURES     (0),//(1),这里设置mirror不发送数据。为接收端
      .QUICK_STARTUP           (0),//(0),
      .STATISTICS_GATHERING           (0),//(0),
      .C_LINK_WIDTH        (0) //(1)
  )
   srio_example_top_mirror
     (.sys_clkp                (sys_clkp),
      .sys_clkn                (sys_clkn),

      .sys_rst                 (sys_rst),

      // cross over serial data lines here
      .srio_rxn0               (srio_txn0),
      .srio_rxp0               (srio_txp0),

      .srio_txn0               (srio_rxn0),
      .srio_txp0               (srio_rxp0),

      .sim_train_en            (1'b1),
      .led0                    (led0_mirror)
     );

仿真结果：


port_initialized 和link_initialized在77us的时候拉高，RapidIP核初始化完成。

发送数据时序：

142us左右在开始往primary的tx口发数据，时钟标准为log_clk。
第一个时钟周期：valid有效的第一个时钟周期为发送头数据包，紧接着RapidIP会把ready信号拉低一个时钟周期。
第二个时钟周期：数据0000...已经发送到tx的data口，但是此时RapidIP的ready为低电平，这个数据不会被视为有效数据，所以要维持到ready为高。
第三个时钟周期：ready信号为高，说明RapidIP会在这个时钟周期内把数据（全0）接收下来。
第四个时钟周期：继续把第二个数据（010101...）接受下来，同时last信号为高表示这个是这一阶段最后一个数据。发送完毕。

需要注意的是在发送完头包之后RapidIP会有把ready拉低一个时钟周期，这个时钟周期内的数据是无效的。下面是接收端的时序。

接收数据时序：

接收端在发送端发送完后，经过一段时间接收到数据。大概在143us（黄色部分波形）
第一个时钟周期：RapidIP会把valid信号拉高，用户应该根据这个信号把数据接收下来。(这里接收到的数据头包跟发送端发送的头包有点不一样，暂时不知道为什么)。
第二个时钟周期：valid信号仍为高，此时data数据线上出现的是发送端发送来的第一个数据（全0）。
第三个时钟周期：valid信号仍为高，此时data数据线上出现的是发送端发送来的第二个数据（0101...），因为这个数据是最后一个数据，所以在这个时钟last同时会被拉高。
第四个时钟周期：第三个时钟周期数据已经传输完毕，所以这个时钟valid信号变成低电平了，但是last信号有可能还会维持多一个时钟周期。在这个时钟周期结束后last也会被拉低。

需要注意的是last会持续2个时钟周期，数据接收的话直接根据valid信号来把数据取下来就ok。这里可以利用log_clk下降沿来取，这样稳一点。

测试1：
将头包改成随便输的数据，测试结果mirror没有接收到任何数据，说明头包里面每个部分的数据还是有意义的不能随便填写。