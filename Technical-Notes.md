The application uses two third-party libraries to parse command line options and weather data:  NDesk and JSON.Net.  Both are cost-free and well-maintained.  The risk that code development will lapse or cease is extremely low.

The parsed data is saved in the following pre-defined format:

    [space][carriage return line feed]
    981[space][carriage return line feed]
    SACN61 [airport code][UTC datetime][space][carriage return line feed]
    [parsed data]=[carriage return line feed]

The application will currently only parse data that occurs in an HTML document in the following format:

    <html>
    <a href="CYNR_metar.html" TARGET="_self">Return to Metar</a>
    <BR>METAR CYNR 042000Z AUTO 05004KT 020V090 9SM FEW032 OVC045 12/06 A3015 RMK AO2 SLP217<br>METAR CYNR 041900Z AUTO 35008KT 9SM BKN030 OVC039 12/06 A3014 RMK AO2 SLP214[...]
    </html>

This is subject to change, but will require additional code classes to prevent encapsulation (strategy pattern or similar).


Files are saved using the following file naming convention:

    SACN61.[airport code].[UTC datetime].[int]

To reset the extension to the number 1 each day, we compare the current time against the last file creation time to see if the day changed.  The only risk here is that someone creates arbitrary files that supercede the automatically generated ones or delete files in the sequence.  This could throw off the count used to determine the next integer file extension.  Impossible to control, really.

The mail function is simple and does not incorporate sophisticated options such as authentication or encryption.  This could change, but the question is whether to hard code any of it or just use configuration data or command line arguments.