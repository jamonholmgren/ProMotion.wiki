
## Logger

*Accessible from ProMotion.logger or PM.logger ... you can also set a new logger by setting `PM.logger = MyLogger.new`*

<table>
  <tr>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>log(label, message_text, color)</td>
    <td>
      Output a colored console message.<br />
      Example: <code>PM.logger.log("TESTING", "This is red!", :red)</code>
    </td>
  </tr>
  <tr>
    <td>error(message)</td>
    <td>
      Output a red colored console error.<br />
      Example: <code>PM.logger.error("This is an error")</code>
    </td>
  </tr>
  <tr>
    <td>deprecated(message)</td>
    <td>
      Output a yellow colored console deprecated.<br />
      Example: <code>PM.logger.deprecated("This is a deprecation warning.")</code>
    </td>
  </tr>
  <tr>
    <td>warn(message)</td>
    <td>
      Output a yellow colored console warning.<br />
      Example: <code>PM.logger.warn("This is a warning")</code>
    </td>
  </tr>
  <tr>
    <td>debug(message)</td>
    <td>
      Output a purple colored console debug message.<br />
      Example: <code>PM.logger.debug(@some_var)</code>
    </td>
  </tr>
  <tr>
    <td>info(message)</td>
    <td>
      Output a green colored console info message.<br />
      Example: <code>PM.logger.info("This is an info message")</code>
    </td>
  </tr>
</table>
