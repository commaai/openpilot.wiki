<html>
<body>
<!--StartFragment--><p data-pm-slice="1 3 []"><h3>Background</h3></p><p><span>In the context of Openpilot autosteering on Rivian vehicles (R1S and R1T), achieving a high </span><span><em>latAccelFactor</em></span><span> is critical for precise and responsive control.</span></p><h3>How it Works, in Plain Terms</h3>

<p>When Openpilot requests <strong>steering torque</strong> from the steering motor (EPS), the front wheels begin to turn, causing the vehicle to change direction. This change generates <strong>lateral acceleration</strong> — the sideways force you feel when cornering, measured in <em>m/s²</em>, on a scale of 0 m/s² (minimum) to 3 m/s² (maximum) in order to adhere to ISO safety standards.</p>

<p><strong>latAccelFactor</strong> gives us an estimate of how much lateral acceleration results from a given amount of <strong>steering torque</strong>.</p>

<ul>
  <li><strong>High latAccelFactor</strong>: The car responds easily to torque. The EPS (Electronic Power Steering) needs to apply <em>less</em> force to achieve a sharp turn.</li>
  <li><strong>Low latAccelFactor</strong>: The car responds slowly. The EPS must apply <em>more</em> force to produce the same turning effect.</li>
</ul>
<h3>Why a Uniform Torque Limit Is a Problem (Given Varying <em>latAccelFactor</em>)</h3>

  <p>
    The core of the issue is that the steering system Openpilot currently uses for the Rivian is torque-based: it issues a torque command to the EPS (electric power steering) motor, and that torque is translated into a steering angle change, which then produces a lateral acceleration (m/s&sup2;). The relationship is represented by the vehicle’s <em>latAccelFactor</em> &mdash; how much lateral acceleration results from a unit torque input.
  </p>

  <p>
    Because <em>latAccelFactor</em> can vary widely between different vehicles (or even just different tire setups on the same vehicle), using a universal torque ceiling introduces a mismatch:
  </p>

  <ul>
    <li>
      <strong>High <em>latAccelFactor</em> setups:</strong> a moderate torque input already yields a large lateral acceleration. Such a vehicle may already be close to the safety ceiling (e.g., near 3.0&nbsp;m/s&sup2;) with the current torque settings.
    </li>
    <li>
      <strong>Low <em>latAccelFactor</em> setups:</strong> the same torque input produces only modest lateral acceleration &mdash; the steering feels sluggish, even though the EPS motor has more margin to spare.
    </li>
  </ul>

  <p>
    Because the system uses a single, universal maximum steering torque, you can’t raise that cap just for the low-<em>latAccelFactor</em> vehicles without risking that the high-<em>latAccelFactor</em> ones will exceed safety limits.
  </p>
<p>
  While the system does impose a universal torque ceiling, Rivian owners do have some degree of control over this limitation. By replacing their tires with models that provide a more favorable <em>latAccelFactor</em> (such as stiffer sidewalls or higher-performance compounds), drivers can effectively unlock more usable steering torque from the EPS. This tire choice can improve steering responsiveness within the same torque ceiling, reducing the underactuation experienced on less optimal setups.
</p>
<h2>How Tire Choice Affects LatAccelFactor</h2>

<table>
  <thead>
    <tr>
      <th>Tire Characteristic</th>
      <th>Effect on LatAccelFactor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Stiff or reinforced sidewalls (often EV-optimized tires)</td>
      <td>Increases latAccelFactor</td>
    </tr>
    <tr>
      <td>Soft, flexible sidewalls</td>
      <td>Decreases latAccelFactor</td>
    </tr>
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
  </tbody>
</table>
<h3>✅ Tire Selection Prioritized for Openpilot Autosteering Performance</h3>

<ol>
  <li><strong>Look for EV-rated or E1 load-rated tires</strong> — These are <em>essential</em> for optimal Openpilot autosteering performance and seem to be the factor that makes the most difference. Reinforced sidewalls handle EV weight and reduce flex, improving steering accuracy.</li>
  <li><strong>Select tires with firm sidewalls and strong load ratings</strong> — Less flex means better steering control for Openpilot during lateral maneuvers.</li>
  <li><strong>Prefer tires with low rolling resistance</strong> — Lower friction helps the vehicle respond more quickly to steering input.</li>
</ol>
<div><hr></div><p><span><strong>Summary in Plain Terms:</strong></span></p><blockquote><p><span>If you want Openpilot on your Rivian to steer sharply and cleanly, tough tires with firm sidewalls. Look for EV or E-rated tires that are specifically built to support the weight of Electric Vehicles.</span></p></blockquote><div><hr></div>
<h2>Top Tire Recommendations for Openpilot Autosteering</h2>

<table>
  <thead>
    <tr>
      <th>Tire</th>
      <th>Type</th>
      <th>EV or E-Rated</th>
      <th>Performance for Openpilot Steering</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Continental TerrainContact H/T</td>
      <td>Highway Terrain (All-Season)</td>
      <td>No</td>
      <td>Excellent — 2.8 m/s² (R1S)</td>
    </tr>
    <tr>
      <td>Michelin Defender LTX M/S2</td>
      <td>All-Season</td>
      <td>Yes</td>
      <td>Very Good — 2.3–2.7 m/s² (varies by config)</td>
    </tr>
    <tr>
      <td>Toyo Open Country AT III EV</td>
      <td>All-Terrain</td>
      <td>Yes</td>
      <td>Very Good — 2.2–2.7 m/s² (varies by config)</td>
    </tr>
    <tr>
      <td>Cooper Discoverer ATP II</td>
      <td>All-Terrain</td>
      <td>Yes</td>
      <td>Very Good — 2.7 m/s² (R1T)</td>
    </tr>
    <tr>
      <td>BFGoodrich All-Terrain T/A KO3</td>
      <td>All-Terrain</td>
      <td>Yes</td>
      <td>Moderate — 2.3 m/s² (R1T)</td>
    </tr>
  </tbody>
</table>

<div><hr></div><p><span><strong>Important Factors Beyond Tires:</strong></span></p><p><span><strong>Wheelbase Effects:</strong></span></p><ul data-spread="false"><li><p><span>The Rivian R1S has a shorter wheelbase (~121 inches) compared to the R1T (~135 inches).</span></p></li><li><p><span>A shorter wheelbase naturally allows the R1S to respond more quickly to steering commands, boosting latAccelFactor.</span></p></li><li><p><span>Even with identical tires and EPS hardware, the R1S will show a higher latAccelFactor compared to the R1T simply due to basic vehicle physics.</span></p></li></ul><p><span>This means some tire performance differences are not just about the tire itself but also about the underlying platform differences between the R1S and R1T.</span></p><p><span><strong>Clarifying Wheel Size Effects:</strong></span></p><ul data-spread="false"><li><p><span>Larger wheels (22") can help by slightly stiffening the sidewall and reducing flex, but the effect on latAccelFactor is generally small.</span></p></li><li><p><span>In practice, tire construction, sidewall stiffness, and friction characteristics have a much larger impact than wheel diameter alone.</span></p></li><li><p><span>For example, the Michelin Defender LTX M/S2 showed identical latAccelFactors on 20", 21", and 22" wheels on the R1T, demonstrating that a well-constructed tire can minimize the influence of wheel size on steering response.</span></p></li></ul><div><hr></div>
<div><h3>Rivian Openpilot Steering Torque Study Results (9/18/2025)</h3>
<table style="color: white; font-family: Arial, sans-serif; font-size: 14px;">
  <thead>
    <tr>
      <th>R1S/R1T</th>
      <th>EPS P/N</th>
      <th>Lat accel factor (m/s²)</th>
      <th>Wheel Diameter</th>
      <th>Tire</th>
      <th>EV or E-rated</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00001953-H</td><td>2.8</td><td>22</td><td>Continental TerrainContact HT</td><td>N</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00001953-H</td><td>2.7</td><td>22</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00439050-D</td><td>2.7</td><td>20</td><td>Toyo Open Country AT III EV</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.7</td><td>20</td><td>Cooper Discoverer ATP II</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00439050-D</td><td>2.6</td><td>22</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00439050-D</td><td>2.6</td><td>20</td><td>Goodyear Territory AT RIV</td><td>Y</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00439050-D</td><td>2.5</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.5</td><td>20</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-G</td><td>2.4</td><td>22</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00781638-B</td><td>2.4</td><td>22</td><td>Pirelli Scorpion MS Electric</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.4</td><td>20</td><td>Nokian Hakkapelitta R5 SUV</td><td>N</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00439050-D</td><td>2.3</td><td>20</td><td>Nokian Hakkapelitta R5 SUV</td><td>N</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.3</td><td>20</td><td>BFGoodrich AT T/A KO3</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.3</td><td>20</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.2</td><td>20</td><td>Toyo Open Country AT III EV</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.2</td><td>21</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-H</td><td>2.1</td><td>20</td><td>Goodyear Territory AT</td><td>N</td></tr>  
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00439050-D</td><td>2.1</td><td>20</td><td>Michelin Defender LTX m/s2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.2</td><td>21</td><td>Michelin LTX AT2</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1S</td><td>PT00439050-D</td><td>2.2</td><td>22</td><td>Nokian One HT</td><td>Y</td></tr>
    <tr style="background-color: #d9ead3;"><td>R1T</td><td>PT00001953-H</td><td>2.2</td><td>21</td><td>Hankook iON</td><td>Y</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00781638-B</td><td>2.2</td><td>20</td><td>Goodyear Territory AT</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00439050-D</td><td>2.1</td><td>20</td><td>Michelin Defender LTX m/s2</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-G</td><td>2.0</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00001953-H</td><td>2.0</td><td>21</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00001953-H</td><td>1.9</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-H</td><td>1.9</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-H</td><td>1.9</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00439050-D</td><td>1.9</td><td>22</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00781638-B</td><td>1.8</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1S</td><td>PT00001953-H</td><td>1.7</td><td>22</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-H</td><td>1.7</td><td>20</td><td>General Grabber HTS60</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-G</td><td>1.7</td><td>20</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00001953-H</td><td>1.7</td><td>21</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00439050-D</td><td>1.6</td><td>21</td><td>Factory Pirellis</td><td>N</td></tr>
    <tr style="background-color: #fce5cd;"><td>R1T</td><td>PT00439050-D</td><td>1.6</td><td>21</td><td>Factory Pirellis</td><td>N</td></tr>
  </tbody>
</table>
</div>
<!--EndFragment-->
</body>
</html>