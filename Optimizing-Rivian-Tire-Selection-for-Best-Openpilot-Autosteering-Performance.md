<html>
<body>
<!--StartFragment--><p data-pm-slice="1 3 []"><span><strong>Optimizing Tire Choice for Best Openpilot Autosteering Performance on Rivian R1S and R1T</strong></span></p><div><hr></div><p><span><strong>Background</strong></span></p><p><span>In the context of Openpilot autosteering on Rivian vehicles (R1S and R1T), achieving a high </span><span><em>latAccelFactor</em></span><span> is critical for precise and responsive control.</span></p><p><span><strong>LatAccelFactor (lateral acceleration factor)</strong></span><span> simply measures how easily the vehicle responds to a steering command:</span></p><ul data-spread="false"><li><p><span><strong>Higher latAccelFactor</strong></span><span> = Rivian turns more quickly with less steering effort.</span></p></li><li><p><span><strong>Lower latAccelFactor</strong></span><span> = Rivian requires more steering input to achieve the same amount of turning.</span></p></li></ul><p><span>Tire choice, vehicle wheelbase, wheel size, and sidewall stiffness significantly impact latAccelFactor, even when the EPS (Electric Power Steering) system hardware is identical.</span></p><p><span><em>Note:</em></span><span> In the data, the "R1S/R1T" column identifies whether the configuration applies to the Rivian R1S SUV or R1T pickup truck.</span></p><div><hr></div>
<h4>How Tire Choice Affects LatAccelFactor</h4>

<table>
  <thead>
    <tr>
      <th>Tire Characteristic</th>
      <th>Effect on LatAccelFactor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Street/Highway tires (H/T, Touring)</td>
      <td>Increases latAccelFactor (quicker steering response)</td>
    </tr>
    <tr>
      <td>All-terrain/Mud-terrain tires</td>
      <td>Decreases latAccelFactor (slower, softer steering)</td>
    </tr>
    <tr>
      <td>Low rolling resistance</td>
      <td>Increases latAccelFactor</td>
    </tr>
    <tr>
      <td>Larger wheels (22")</td>
      <td>Can slightly increase latAccelFactor (stiffer sidewalls)</td>
    </tr>
    <tr>
      <td>Smaller wheels (20")</td>
      <td>Can slightly decrease latAccelFactor (more sidewall flex)</td>
    </tr>
    <tr>
      <td>Stiff or reinforced sidewalls (often EV-optimized tires)</td>
      <td>Increases latAccelFactor</td>
    </tr>
    <tr>
      <td>Soft, flexible sidewalls</td>
      <td>Decreases latAccelFactor</td>
    </tr>
  </tbody>
</table>


<div><hr></div><p><span><strong>Checklist for Choosing Tires to Maximize Openpilot Steering Performance on Your Rivian</strong></span></p><p><span>✅ Choose </span><span><strong>street-focused tires</strong></span><span> (Highway Terrain or Touring All-Season).</span><br><span>✅ Prefer tires with </span><span><strong>low rolling resistance</strong></span>.</span><br><span>✅ Look for </span><span><strong>EV-rated</strong></span><span> or </span><span><strong>reinforced sidewall</strong></span><span> tires when possible.</span><br><span>✅ Opt for </span><span><strong>larger wheel sizes</strong></span><span> (22" wheels preferred if available).</span><br><span>✅ Select tires with </span><span><strong>firm sidewalls</strong></span><span> and good load ratings (E1 load rating helps but is not mandatory).</span></p><p><span><strong>Tires to Avoid if Prioritizing LatAccelFactor:</strong></span></p><ul data-spread="false"><li><p><span>Aggressive </span><span><strong>all-terrain (A/T)</strong></span><span> or </span><span><strong>mud-terrain (M/T)</strong></span><span> tires.</span></p></li><li><p><span>Ultra-high-grip tires without stiff sidewalls.</span></p></li><li><p><span>Tires paired with smaller 20" wheels or excessive sidewall flex.</span></p></li></ul><div><hr></div><p><span><strong>Summary in Plain Terms:</strong></span></p><blockquote><p><span>If you want Openpilot on your Rivian to steer sharply and cleanly, pick smooth, tough street tires with big wheels and firm sidewalls. Look for EV or Touring tires and avoid chunky off-road ones.</span></p></blockquote><div><hr></div><p><span><strong>Good Example Tires from Rivian Testing:</strong></span></p><ul data-spread="false"><li><p><span><strong>Continental TerrainContact H/T</strong></span></p></li><li><p><span><strong>Michelin Defender LTX M/S2</strong></span></p></li></ul><p><span><strong>Tires to Be Cautious About for High LatAccelFactor:</strong></span></p><ul data-spread="false"><li><p><span><strong>Factory Pirellis</strong></span></p></li><li><p><span><strong>General Grabber HTS60</strong></span></p></li></ul><p><span><strong>Special Tire Notes:</strong></span></p><ul data-spread="false"><li><p><span><strong>Toyo Open Country AT III EV:</strong></span><span> This tire performs unusually well for an all-terrain option. On the R1S, it achieved a high latAccelFactor of 2.7 m/s², comparable to street tires. Its EV-rated design (stronger sidewalls) and moderate friction coefficient help maintain good steering response. On the R1T, however, latAccelFactor drops to 2.2 m/s², due in part to the R1T's longer wheelbase.</span></p></li></ul><div><hr></div><p><span><strong>Quick Final Summary:</strong></span></p><ul data-spread="false"><li><p><span><strong>Best LatAccelFactor</strong></span><span> = Street tires + Low friction + Stiff sidewalls + Big wheels.</span></p></li><li><p><span><strong>Worst LatAccelFactor</strong></span><span> = Off-road tires + High friction + Soft sidewalls + Smaller wheels.</span></p></li></ul><p><span>Selecting the right tires is one of the simplest but most powerful ways to make Openpilot autosteering on your Rivian R1S or R1T perform better, feel sharper, and stay more predictable.</span></p><div><hr></div><p><span><strong>Important Factors Beyond Tires:</strong></span></p><p><span><strong>Wheelbase Effects:</strong></span></p><ul data-spread="false"><li><p><span>The Rivian R1S has a shorter wheelbase (~121 inches) compared to the R1T (~135 inches).</span></p></li><li><p><span>A shorter wheelbase naturally allows the R1S to respond more quickly to steering commands, boosting latAccelFactor.</span></p></li><li><p><span>Even with identical tires and EPS hardware, the R1S will show a higher latAccelFactor compared to the R1T simply due to basic vehicle physics.</span></p></li></ul><p><span>This means some tire performance differences are not just about the tire itself but also about the underlying platform differences between the R1S and R1T.</span></p><p><span><strong>Clarifying Wheel Size Effects:</strong></span></p><ul data-spread="false"><li><p><span>Larger wheels (22") can help by slightly stiffening the sidewall and reducing flex, but the effect on latAccelFactor is generally small.</span></p></li><li><p><span>In practice, tire construction, sidewall stiffness, and friction characteristics have a much larger impact than wheel diameter alone.</span></p></li><li><p><span>For example, the Michelin Defender LTX M/S2 showed identical latAccelFactors on both 20" and 22" wheels on the R1T, demonstrating that a well-constructed tire can minimize the influence of wheel size on steering response.</span></p></li></ul><!--EndFragment-->
</body>
</html>